# Design Changelog

## DR-20261111-01 — The court answers the field
- **Change:** dialogue gains its `event` category for battle results. Eight authored points — field won/lost, siege won/held/lost/taken, sea won/lost — are spoken by the court that read the verdict, never by the reader: a land attacker victory or attacker advantage speaks for the attacker, a defender victory for the defender, a siege is told from a field battle by the report's own `battle_mode` and splits by the part the speaker played (a wall carried, a wall kept, a siege raised, a town lost), and at sea a beaten squadron that withdraws still lost the water, so its withdrawal is the verdict. A standoff, a mutual ruin, an unopposed capture and a beat naming a court outside the pair write nothing. Only a battle the human crown was party to is recorded — a `battleFought` event carrying `{kind, winner}`, written by the real combat pass for land and sea alike — so the panel never carries words nobody reads and the log needs no new snapshot field. `battleFought` is not narrated in the pair's chronicle, so diplomatic history stays diplomatic and no agenda reads a battle as a diplomatic act; `for_pair` now scans the log newest-first instead of the chronicle, so the newest voiced act leads the envoy strip. The pick stays the `(turn, speaker, viewer, point)` hash, so a reloaded campaign speaks the same words. Closes DR-20261110-04's deferred battle beats; era change stays deferred because the campaign has no era model.
- **Impact:** [dialogue-and-mood](dialogue-and-mood) § Design intent, § Playable slice; [dialogue-management](dialogue-management) § Playable slice; [dialogue-content-and-yarn](dialogue-content-and-yarn) § Playable slice; `scripts/rules/{dialogue_catalog,dialogue_events}.gd`, `scripts/session/play_session.gd`, `tests/{test_dialogue_rules,test_army_orders}.gd`, `docs/dialogue.md`.
- **Record:** [DR-20261111-01](dr-20261111-01)

## DR-20261110-35 — The crown's charge opens the age
- **Change:** a new campaign opens on the crown's charge instead of dropping straight onto the chart. `CampaignIntro` composes a printed broadside — a kicker, the title `THE CROWN'S CHARGE`, a stamp naming the campaign's own year and the seat the chart confirmed, one of three authored addresses to the player's leader by name, and the age's terms (31 Old World provinces to win, the calendar cap or "no calendar closes this age", and the number of rival crowns) — and `IntroScreen` prints it. The gate sits between the capital chart and the first turn, so no map runs behind it and orders and the calendar stay shut; BEGIN, the platform back request and Escape are the same one dismissal and the press is consumed. The words are picked by a salt of the map seed and crown, so a replay speaks alike. A load installs the map screen directly, so a campaign under way never repeats the charge and nothing is persisted. Closes the `game_start_intro` deferral.
- **Impact:** [dialogue-management](dialogue-management) § Kinds (When), § Playable slice; [dialogue-content-and-yarn](dialogue-content-and-yarn) § Playable slice; `scripts/rules/campaign_intro.gd` (new), `scripts/ui/intro_screen.gd` (new), `scenes/intro.tscn` (new), `scenes/main.gd`, `tests/test_campaign_intro.gd` (new), `tests/test_menu_flow.gd`, `tools/e2e_smoke.gd`, `tests/impact_map.toml` (new `intro` domain), `docs/dialogue.md`.
- **Record:** [DR-20261110-35](dr-20261110-35)

## DR-20261110-34 — Three scripts and a deterministic enemy
- **Change:** Quick Battle gives each side 3 CP a round, spent by walking its plan's ordered action list (aggressive / balanced / defensive, siege and field scripts published); the side the human does not command chooses deterministically — scenario plan, then crown plan, then a firearmless siege garrison sallies, then any army at cavalry share ≥ 0.3 is aggressive, else defender defensive / attacker balanced — and the automatic sally never overrules the crown's own plan.
- **Impact:** [quick-battle](quick-battle) § Turn structure and actions (3 CP, § The plan scripts, § The opposing script), § Acceptance Criteria; [siege-mechanics](siege-mechanics) § Gates and Sortie; `scripts/rules/quick_battle_actions.gd`, `scripts/rules/quick_battle.gd`, `tests/test_quick_battle_rules.gd`.
- **Record:** [DR-20261110-34](dr-20261110-34)

## DR-20261110-33 — The crown's plan is the only hand
- **Change:** a crown holds one Quick Battle battle plan as a standing order — per crown, not per army — that commands every battle the human is party to that turn (attacking or defending), is cycled crown-wide from any own army's dossier with a toast and a plate line, and is saved with the campaign (a legacy save without it loads as balanced).
- **Impact:** [quick-battle](quick-battle) § Turn structure and actions (§ The crown's plan), § Acceptance Criteria; [campaign-persistence](campaign-persistence) § Snapshot contract; `scripts/session/play_session.gd`, `scripts/rules/quick_battle_actions.gd`, `scripts/save/save_codec.gd`, `scripts/map/map_play_armies.gd`, `scripts/ui/army_panel.gd`, `tests/{test_quick_battle_rules,test_save_codec}.gd`.
- **Record:** [DR-20261110-33](dr-20261110-33)

## DR-20261110-32 — A Minor town's manufactures go to market
- **Change:** a Minor or Tribe province whose town is at level 2 or 4 publishes its town manufactures as priority-1 auto-offers under the seller's name, sourced at the province town; the bonus reads non-Great-Power extraction (minerals stay in the ground), spends no raw, labour or cargo, so the estates are still offered in full; the town tile can never be bought, so first right of refusal and the relation share never attach to town output. No play path develops a Minor or Tribe town yet, so a normal campaign is unchanged.
- **Impact:** [extraction-and-improvements](extraction-and-improvements) § Town manufacturing bonus; [world-market](world-market) § Minor and tribe auto-sell, acceptance criteria; `scripts/rules/minor_market.gd`, `tests/test_economy_rules.gd`.
- **Record:** [DR-20261110-32](dr-20261110-32)

## DR-20261110-31 — A rival's merchant walks to the deed and signs it
- **Change:** Rivals run the published Merchant order. An idle Merchant buys only the tile it stands on — a charted Minor or Tribe province's resource tile with an embassy, no war, a prospected mineral where needed and a price the treasury covers — and otherwise walks one legal step toward the nearest such deed. A court trains one Merchant once Merchant Companies is researched, a buyable deed is on offer and the purse covers 2,000 cash + 4 paper; the deed is charged to that court's own ledger, never the human's, and no ledger means no deed. A court holding the merchant tech and a price it can pay values the next Consulate/Embassy with that Minor or Tribe at +12 utility and offers it even when its improve-relations desire is below the usual bar. Completed rival deeds redraw borders and tint; war scoring is untouched.
- **Impact:** [ai-architecture](ai-architecture) § Merchant land purchase; [civilian-work-planner](civilian-work-planner) § Playable slice; `scripts/ai/{ai_merchant_work,ai_civilian_planner,ai_diplomacy_offers,ai_parameter_registry}.gd`, `scripts/rules/land_purchase.gd`, `scripts/map/{civilian_layer,map_play_civilians}.gd`, `tests/test_ai_merchant.gd`, `docs/{ai,civilians}.md`.
- **Record:** [DR-20261110-31](dr-20261110-31)

## DR-20261110-30 — A peaceful navy comes home to its harbour
- **Change:** a rival court at peace brings every unengaged sea-going squadron home instead of holding open water: it docks when its own home harbour borders its zone, else enters the next charted zone on the sea path; home is the seat while the seat is its own and has a harbour, else the lowest-id own harbour; stations, beachheads and embarked armies or civilians keep their post; a squadron reaching the seat merges into the home squadron by hull instance so its holds count at home; every homeward order is a named trace entry. War-time hunt/hold is unchanged.
- **Impact:** [ai-architecture](ai-architecture) § Naval policy; `scripts/ai/ai_naval_planner.gd`, `scripts/map/map_play_fleet_ai.gd`, `tests/test_ai_rules.gd`, `docs/ai.md`.
- **Record:** [DR-20261110-30](dr-20261110-30)

## DR-20261110-29 — The auction opens: orders, first refusal and profit shares
- **Change:** one global order book clears once at the turn's close; bids and offers carry integer priority, Minor/Tribe estates publish per-tile auto-offers, first right of refusal fills the owning court first, the tile owner earns the full relation-linear share and other embassy courts earn a 10% kickback, subsidies adjust the settled deal, unfilled Great-Power orders carry forward, and prices move from filled bids and submitted offers.
- **Impact:** [world-market](world-market) § Trade orders, § Price discovery, § Favored Trading Partner, § Subsidy, § First right of refusal, § Minor and tribe auto-sell; `scripts/rules/market_*.gd`, `scripts/rules/first_right.gd`, `scripts/rules/minor_market.gd`, `scripts/map/map_play_market.gd`, ledger and AI market paths; `tests/test_market_engine.gd`.
- **Record:** [DR-20261110-29](dr-20261110-29)

## DR-20261110-28 — Watching is not seeing: what a watched court's page may print
- **Change:** The Gazette's masking sentence is resolved into three tiers. A watched court's diplomatic acts stay public news; its land and sea battles (and the provinces taken or lost with them) print only when the crown's own chart holds the province or sea zone at `fogged` or better, and never with casualty numbers; a rival court's finished technologies never print, staying the spy's court report and the dossier's tech-thief evidence. The crown's own news keeps every number, and a turn whose items are all withheld still archives an empty sheet.
- **Impact:** [the-gazette](the-gazette) § Courts of interest, § What the crown can know (new), § Item catalog, § PlayerView and masking, § Current product; [civilian-units](civilian-units) § Spy — court reports; `scripts/rules/{gazette,gazette_copy}.gd`, `scripts/map/map_play_gazette.gd`, `tests/test_gazette.gd`.
- **Record:** [DR-20261110-28](dr-20261110-28)

## DR-20261110-27 — Three gates, broken ground and a sally before the wall
- **Change:** Siege depth closes the terrain, gate and town-tile deferrals. One contested lane reads its terrain from the province (hills → `hill`, forest → `woods`, swamp → `marsh`, `town` where a fort rings open ground); volleys and assaults are weaker into broken ground and only a defending entrenchment takes the cover bonus. A fort has three gates; each opens after `ceil(wall HP / 3)` wall casualties (4/7/10), a breach ends the wall's damage reduction and lets attackers into the behind lane by the share of gates lost, and melee-only besiegers can neither damage the wall nor pass a gate. The defender gains a dedicated **Sortie** order (2 CP, every regiment strikes, garrison exposed), with hold-or-sally defender scripts and an automatic sally for a firearmless garrison. `build_fort` now targets the province town tile wherever the engineer stands. A visual **Battle Simulator** (`tools/run.sh scenes/battle_sim.tscn`) runs the live resolver over a sandbox with ground, fort, gates and steppable rounds.
- **Impact:** [siege-mechanics](siege-mechanics) § Quick Battle lanes, § Gates and Sortie, § Acceptance Criteria; [quick-battle](quick-battle) § Purpose and current phase scope, § Terrain, § Emplaced fort artillery, § Core actions, § Acceptance Criteria; [civilian-units](civilian-units) § Work Order Summary; `scripts/rules/{siege_lanes,quick_battle_actions,quick_battle,fort_rules,civilian_work,battle_scenario}.gd`, `scripts/ui/{quick_battle_art,quick_battle_copy,quick_battle_field,quick_battle_overlay,battle_sim_screen,battle_sim_setup}.gd`, `scenes/battle_sim.tscn`, `tests/{test_siege_depth,test_battle_sim,test_fort_rules,test_quick_battle_rules,test_quick_battle_overlay}.gd`, `docs/{forts,armies,battle-sim,testing}.md`.
- **Record:** [DR-20261110-27](dr-20261110-27)

## DR-20261110-26 — A rival routes its cargo home
- **Change:** Rival cargo transport is live. Each court sizes its need as colonial tonnage shipped plus tonnage left ashore plus `cargo.trade_holds` (4), walks up to `cargo.max_routes` (2) idle merchant squadrons one legal move toward the seat (docking when the harbour borders, else the next `AiSeaRoute` zone), and lays down at most one merchant hull through `FleetYard` when the projected berths still fall `cargo.min_launch_shortfall` (4) short, keeping `cargo.min_treasury` (1,500) in the purse. Warships, moved fleets, and squadrons carrying armies or colonists keep their course. Every hold, step and ducat reads the shared rules, no step enters water held by a squadron the court is at war with, and the observer trace names the routes and the hull.
- **Impact:** [economy-planner](economy-planner) § Playable slice; [ai-architecture](ai-architecture) § World-market participation; `scripts/ai/{ai_cargo_planner,ai_parameter_cargo}.gd` (new), `scripts/map/map_play_cargo_ai.gd` (new), `scripts/ai/{ai_parameter_registry,ai_turn_log}.gd`, `scripts/map/map_play_economy_ai.gd`, `tests/test_ai_cargo.gd` (new), `tests/impact_map.toml`, `docs/ai.md`.
- **Record:** [DR-20261110-26](dr-20261110-26)

## DR-20261110-25 — The spy writes what only the spy can see
- **Change:** The court dossier gains the three deferred depths. A spy that ends the resolved turn in a rival Great Power's land writes what only it can see into the court chronicle: a finished study as `spyTechObserved` (weighed `tech_thief` +2, so that agenda finally has an evidence path) and the works its builders began as one `spyBuildObserved` per turn (estates, towns, roads, ports, forts, rails — build notes that weigh on no agenda). Neither kind is narrated in the pair's chronicle, so intelligence never reads as a diplomatic act; both are stamped with the turn they resolved. Every agenda row now carries the observations that fed it, points included, and a new `CourtDossierScreen` opens from the summary's "Full dossier · N observations · timeline" button: leader and archetype, holdings against the crown's, the reading, six agenda rows that unfold their own timeline (the best guess starts open), the whole observation list and the behaviour/build notes. Back/Escape closes it before the map or the court panel hears the press.
- **Impact:** [ai-dossier](ai-dossier) § Playable slice, [hidden-agendas](hidden-agendas) § Playable slice, [civilian-units](civilian-units) § Spy — court reports; `scripts/rules/{intel_dossier,diplomacy_state}.gd`, `scripts/map/map_play_spies.gd`, `scripts/ui/{court_dossier,court_dossier_screen,diplomacy_panel,diplomacy_hud,game_hud,back_request}.gd`, `scripts/map/map_play_setup.gd`, `tests/{test_intel_dossier,test_court_dossier_screen,test_diplomacy_panel,test_espionage}.gd`, `tests/impact_map.toml`, `docs/intel-dossier.md`.
- **Record:** [DR-20261110-25](dr-20261110-25)

## DR-20261110-24 — The line's stats decide the field
- **Change:** Quick Battle now aggregates tactical stats, closing the count-based formula's deferral. Side effective strength is `Σ ((FPN + FPM) × chevronMultiplier × healthFraction)` over the deployed slice, scaled by `cohesion / 3` and the side's combat modifiers; reserves behind the deployment limit never count. An action's published casualty share is spent as weight — `ceil(share × acting side weight / enemy mean deployed regiment weight)` — so a guard line breaks more men than a levy line and a veteran or fresher enemy line loses fewer to the same blow. Living emplaced guns weigh their emplaced type (`FPN + FPM`) scaled by their remaining HP share; the aggregate emplaced bonus is still never added on this path.
- **Impact:** [quick-battle](quick-battle) § Purpose and current phase scope, § Cohesion and effective strength, § Acceptance Criteria; `scripts/rules/{army_modifiers,quick_battle,quick_battle_actions,quick_battle_battery}.gd`, `tests/test_quick_battle_rules.gd`, `docs/armies.md`.
- **Record:** [DR-20261110-24](dr-20261110-24)

## DR-20261110-23 — The navy sails only charted water
- **Change:** The naval pass closes DR-20261110-21's deferral. `AiNavalPlanner` now takes the courts' charts: a destination zone is a candidate only when the sailing court's own chart holds it (any water tile at fogged or better), so a hostile squadron in uncharted water is neither seen nor hunted, and `charts_water` is the one test (a null chart answers yes for fixtures). A rival posts no blockade on a zone it has not charted and a standing blockade on water its chart no longer holds lapses. Every rival sortie or pursuit that moves charts the zone it enters for its own court through the voyages' existing reveal hook, and the human's fog is never painted by a rival's move. A new `naval_fog` tier-1 domain (visibility, AI rules/invasion, fleet missions/orders) replaces the twelve-suite fleet set for these two files so the slice fits the five-minute PR job.
- **Impact:** [ai-architecture](ai-architecture) § Naval policy (Current product); [fog-and-exploration](fog-and-exploration) § Visibility Levels (Current product); [ships-and-naval](ships-and-naval) § Missions and Movement; [DR-20261110-21](dr-20261110-21) (deferral closed); `scripts/ai/ai_naval_planner.gd`, `scripts/map/map_play_fleet_ai.gd`, `tests/test_ai_rules.gd`, `tests/impact_map.toml` (new `naval_fog` domain), `docs/ai.md`.
- **Record:** [DR-20261110-23](dr-20261110-23)

## DR-20261110-22 — Guns answer guns on the auto-resolve path
- **Change:** Auto-resolve now loses emplaced guns. The besieging side's deployed field artillery silences one emplaced piece per gun's weight of the train (a piece weighing its emplaced type's `FPN + FPM`: Royal 11, Heavy 15, Siege 19), whole pieces only. The defender's aggregate emplaced bonus is scaled by the guns still standing, and when every piece is silenced the fort drops one level even if the attack is repelled — the Quick Battle downgrade rule on the aggregate path. The land toast names the guns lost and the level lost, marked by a silenced-battery medallion; an unopposed capture keeps its guns.
- **Impact:** [siege-mechanics](siege-mechanics) § Wall Protection § Auto-resolve composite, § Emplaced Artillery § Auto-resolve path, § Acceptance Criteria; `scripts/rules/auto_siege.gd` (new), `scripts/rules/army_combat.gd`, `scripts/map/{battle_report,map_play_armies}.gd`, `scripts/ui/game_hud.gd`, `assets/art/icons/silenced_gun.png`, `tests/{test_fort_rules,test_battle_rules,test_hud_toast}.gd`, `tests/impact_map.toml`, `tools/art/shell-icons.md`, `docs/forts.md`.
- **Record:** [DR-20261110-22](dr-20261110-22)

## DR-20261110-21 — A rival sees only what it charts
- **Change:** Rival fog is live. Every Great Power holds its own grid per region: own provinces and coastal water start visible, Old World foreign land and sea fogged, the New World unknown, and knowledge grows only from that court's own moves — a ship entering a zone charts its water and strict coastal ring, a landing charts the beach, a finished `explore` charts the province — while end-of-turn decay fogs foreign ground and distant water per court. Every AI planner reads its own chart: voyages land only on charted coast and sail charted water (one blind step into the unknown), invasions need a charted hostile or Tribe coast, and an Explorer's explore/prospect/march is gated (the naval pass follows in its own slice). Rivals now explore — an idle Explorer surveys the province it stands in before prospecting or marching — so discovery techs finally have the reveal source `DR-20261109-20` asked for, and the difficulty layer never widens sight.
- **Impact:** [fog-and-exploration](fog-and-exploration) § Visibility Levels, § Fog Decay (Current product); [ai-architecture](ai-architecture) § Design intent (Current product); [advanced-starts](advanced-starts) § NW sea-zone visibility (rivals keep the baseline); `scripts/rules/court_charts.gd` (new), `scripts/map/map_play_court_fog.gd` (new), `scripts/ai/ai_explorer_work.gd` (new), `scripts/session/play_session.gd`, `scripts/map/{map_screen,civilian_layer,map_play_turn,map_play_civilians,map_play_colonisation_ai,map_play_invasion_ai,map_play_economy_ai}.gd`, `scripts/save/save_world.gd`, `scripts/ai/{ai_civilian_candidate,ai_civilian_planner,ai_colonisation_planner,ai_invasion_planner,ai_research_planner}.gd`, `tests/{test_visibility,test_ai_colonisation,test_ai_invasion}.gd`, `tests/impact_map.toml` (new `fog` domain), `docs/ai.md`.
- **Record:** [DR-20261110-21](dr-20261110-21)

## DR-20261110-20 — A deed is a stake a crown defends
- **Change:** Purchased land now weighs in intervention. Any deed inside a province the victim owns keeps its holder at the table, and the holding is the measure of care: one deed floors the AI trial at 25%, two or more at 50%, and the floor only ever raises a warmer relation band. A deed holder that loses the trial protests rather than standing aside — keeping any embassy and pricing the aggression — and a court offered through its deed alone has no embassy to lose. The AI war planner charges a declaration −8 for every warden it would call in, deed holders counted with embassy holders (cap −24), so a protected Minor or Tribe is the harder war. The queued offer records whether the embassy, the deeds or both are at stake, and Declare War prints the wardens by name.
- **Impact:** [diplomacy](diplomacy) § GP–Minor Rules § Intervention (Do Nothing row, Current product); `scripts/rules/{deed_protection,intervention_copy}.gd` (new), `{intervention,diplomacy_orders}.gd`, `scripts/ai/ai_diplomacy_planner.gd`, `scripts/map/map_play_diplomacy.gd`, `scripts/ui/court_prompts.gd`, `tests/{test_deed_protection,test_intervention,test_ai_planner}.gd`, `tests/impact_map.toml`, `docs/{diplomacy,ai}.md`.
- **Record:** [DR-20261110-20](dr-20261110-20)

## DR-20261110-19 — Regiments take wounds and win chevrons
- **Change:** Every regiment instance now carries health (`0..60 + 10 × DEF`) and its own chevrons 0–4 (`×1.0–1.4` firepower). Strength is `(FPN + FPM) × chevrons × healthFraction`; a blow spends health softened by `9/(9+DEF)` (the printed DEF/9 durability), and a wound pass floors at one point so deaths still come only from the casualty list. Quick Battle spends `N × 60` health over the survivors of every blow it lands and marks each hit on the plate; auto-resolve mauls each survivor by `0.5 ×` its side's loss share. Each surviving regiment on the winning side earns one chevron (cap 4, never lost, saved with the army); the wounded recover a quarter of their pool at the start of each turn. The plate floats `−N` damage, draws a health chip and chevron per regiment, names the mauled and the promoted; the toast and the army dossier read the same numbers.
- **Impact:** [combat](combat) § Strength, new § Regiment condition, § Configurable Values, § Acceptance Criteria, § Open Questions; [military-units](military-units) § Stats; [quick-battle](quick-battle) § Cohesion and effective strength; `scripts/rules/{regiment_condition,army_bands,army_garrison}.gd` (new), `{regiment_catalog,army_state,army_modifiers,army_combat,army_movement,quick_battle,quick_battle_actions}.gd`, `scripts/ui/{quick_battle_field,quick_battle_overlay,quick_battle_copy,quick_battle_rail,army_panel,palette}.gd`, `scripts/map/{battle_report,map_play_armies}.gd`, `assets/art/icons/{chevron,medal}.png`, `tests/{test_battle_rules,test_quick_battle_rules,test_quick_battle_overlay}.gd`, `docs/armies.md`.
- **Record:** [DR-20261110-19](dr-20261110-19)

## DR-20261110-18 — A colonial town manufactures from the tons that land
- **Change:** An overseas province now manufactures from the raw its holds deliver: the colony ships raw only, and each delivered commodity is attributed back to its provinces (level 4 before level 2, then most tons, then region and province id) so the published town bonus is paid on landed tonnage — output enters the stockpile in the same phase and never spends a hold; undelivered tons pay nothing. Rival Builders finish towns, scoring the extra manufactures at base prices against their other orders (`civilian.town_upgrade_weight`), and price an overseas town only on the tons that landed; the turn summary names colonial manufactures.
- **Impact:** [extraction-and-improvements](extraction-and-improvements) § Town manufacturing bonus; [civilian-work-planner](civilian-work-planner) § Playable slice; [DR-20261109-18](dr-20261109-18) (deferral closed); `scripts/rules/{economy_overseas,extraction,town_industry}.gd`, `scripts/ai/{ai_builder_work,ai_civilian_planner,ai_parameter_registry,ai_parameter_market}.gd`, `scripts/map/map_play_economy_ai.gd`, `scripts/ui/ledger_text.gd`, `tests/{test_economy_overseas,test_economy_rules,test_ai_builder_work}.gd`, `docs/{economy,ai}.md`.
- **Record:** [DR-20261110-18](dr-20261110-18)

## DR-20261110-17 — Re-equipping in place: the researched tech is the whole price
- **Change:** Nearly every military tech promises an upgrade path, but nothing said whether a Great Power's existing regiments change or what it costs. Now, in the phase after Movement and before Combat, a court's regiments become the newest same-category type its own `techUnlocked` set can build — instance id, army and province kept, the tech the entire price, exactly like the Minor Nation parity pass it sits beside; Bowmen, Knights→Lancers and Lancers top out, and the first heavy cavalry and light artillery start their ladders. The published per-land-battle attack treasury (base 100; Industrial Machinery ×0.75, Modern Military Funding ×0.85, multiplied and floored to 100/75/85/63) is charged once per attacker-versus-defender exchange off the attacker's own ledger, floors at zero, never cancels an attack, and skips unopposed occupations; the battle context now carries every Great Power's tech, and the human's despatches name the ducats spent.
- **Impact:** [tech-tree-military](tech-tree-military) § Economy modifiers (Current product), § Notes; [military-units](military-units) § Re-equipping (Current product); [combat](combat) § Modifiers; `scripts/rules/{regiment_upgrades,army_attack_cost}.gd` (new), `army_combat.gd`, `tech_unlocks.gd`, `tech_catalog.gd`, `scripts/map/{map_play_armies,map_play_campaign,map_play_turn}.gd`, `tests/{test_army_field_rules,test_battle_rules,test_quick_battle_rules,test_research_state}.gd`, `docs/{technology,armies}.md`.
- **Record:** [DR-20261110-17](dr-20261110-17)

## DR-20261110-16 — A court that cares protests, and the declarer's own pen
- **Change:** An AI court that loses the intervention trial now **protests** while its relation with the victim sits in an intervention band (26+): it keeps its embassy, stays at peace and applies the protest penalty to the declarer; below 26 it still stands aside and loses the embassy. The penalty reads the **declarer's** own unlocked tech, so Propaganda costs 5 for AI and human declarations alike; AI declarations hand their ledger's unlocks to the rules and surface their intervention lines as turn news. A protest counts as one point of peacemaker evidence in the court dossier, phrased "Protested X's war on Y."
- **Impact:** [diplomacy](diplomacy) § GP–Minor Rules § Intervention; `scripts/rules/{intervention,diplomacy_rules,diplomacy_orders,intel_dossier}.gd`, `scripts/ai/ai_turn.gd`, `tests/{test_intervention,test_intel_dossier,test_diplomacy_screen}.gd`, `docs/{diplomacy,intel-dossier}.md`.
- **Record:** [DR-20261110-16](dr-20261110-16)

## DR-20261110-15 — The rival works the whole court menu
- **Change:** A rival court now scores every order the court panel offers — overtures, alliance and break, trade pact and revoke, boycott and revoke, subsidy and cancel, grant aid — against each target and emits the highest-utility legal one, still one per court per turn with war above peace above the peaceful menu. Friendly acts are worth the improve-relations desire less what they spend; retaliation is worth how far the standing fell. Offers to a fellow AI court are answered by the published test during the same phase; alliance, overture and a favoured trading pact offered to the human queue for the court's answer, while aid, subsidies, boycotts and breaks apply at once in the rival's voice.
- **Impact:** [diplomacy](diplomacy) § GP AI policy (Peaceful offers, Court proposals); record + indexes. `scripts/ai/ai_diplomacy_offers.gd` (new), `ai_diplomacy_planner.gd`, `ai_turn.gd`, `ai_turn_log.gd`, `scripts/rules/diplomacy_proposals.gd`, `tests/test_ai_diplomacy_offers.gd` (new), `docs/{ai,diplomacy}.md`.
- **Record:** [DR-20261110-15](dr-20261110-15)

## DR-20261110-14 — The Gazette: imperial news at the turn's open
- **Change:** From turn 2 the human crown opens a soft Gazette of the prior turn in thick imperial prose: exclusive World / Our court / Courts of interest classes (display World→player→interest, no cap), a seed watchlist (Embassy/NAP/alliance/war) the player may edit, the full v1 event catalog with no deferrals, and an unbounded saved history screen beside chronicle, spy despatch and toasts.
- **Impact:** [the-gazette](the-gazette) (new); [Home](Home); [turn-time-mapping](turn-time-mapping); [diplomacy](diplomacy); [civilian-units](civilian-units); [campaign-persistence](campaign-persistence); record + indexes. Shipped in this product (PR #195): `scripts/rules/{gazette,gazette_copy,gazette_diplomacy,gazette_state}.gd`, `scripts/map/map_play_gazette.gd`, `scripts/ui/{gazette_plate,gazette_watchlist}.gd`, `scripts/save/save_gazette.gd`, `assets/art/icons/gazette.png`, `tests/{test_gazette,test_gazette_plate}.gd`, `docs/gazette.md`.
- **Record:** [DR-20261110-14](dr-20261110-14)

## DR-20261110-13 — The raid takes cargo, never a hull
- **Change:** A raid pinches cargo and nothing else: no merchant, escort, civilian or warship hull is sunk, captured or damaged by a raid on either side, so the published `shipLossChance`/`civilianPenalty` stay unbuilt and hulls are lost only in naval combat. Cargo at risk is the victim's own bids, never the pooled order book. The crown's own Patrol/Blockade squadrons now raid rival trade by the same formulas when at war, and the seized tonnage lands in the crown's stockpile as prize (no hold needed, never booked as the crown's own import). Each direction rolls on its own deterministic salt; every despatch names the cargo and ends "no hull lost", the worked zone rings on the chart, and the fleet dossier prices a standing blockade's chance and expected prize before the order.
- **Impact:** [ships-and-naval](ships-and-naval) § Trade and Transport Interception; `scripts/rules/{naval_raid,world_market,fleet_missions}.gd`, `scripts/map/{map_play_raids,map_play_fleet_missions,battle_report,map_overlay,map_screen}.gd`, `scripts/session/play_session.gd`, `scripts/audio/{audio_events,map_soundtrack}.gd`, `tests/{test_naval_raid,test_battle_rules}.gd`, `docs/{naval-missions,fleets}.md`.
- **Record:** [DR-20261110-13](dr-20261110-13)

## DR-20261110-12 — The difficulty layer: rival stores and the rival's edge in the field
- **Change:** A new game chooses Introductory, Normal, Hard or Impossible; Normal is the published game. The layer scales a rival court's opening treasury and stockpile (60/100/140/180 %) once, when its ledger is founded, and its land strength when it meets the human crown (85/100/115/130 %), folded into the published side multiplier before terrain and fort. The human crown is never scaled, every rival shares one multiplier so rival-versus-rival battles keep the published ratio, and the level is stored with the campaign and restored on load. Naval strength, AI income and advisor toggles stay outside the layer.
- **Impact:** [ruleset-config](ruleset-config) § Difficulty (current product), § Acceptance Criteria; [combat](combat) § Modifiers, § Configurable Values; [ai-architecture](ai-architecture) § Design intent; `scripts/rules/difficulty.gd` (new), `army_modifiers.gd`, `scripts/ai/ai_state.gd`, `scripts/map/map_play_armies.gd`, `scripts/map/{map_play_diplomacy,map_play_advanced,map_play_economy_ai}.gd`, `scripts/session/{game_config,play_session}.gd`, `scripts/save/save_codec.gd`, `scripts/map_screen.gd`, `scripts/ui/game_setup_screen.gd`, `scenes/main.gd`, `tests/test_difficulty.gd`, `docs/difficulty.md`.
- **Record:** [DR-20261110-12](dr-20261110-12)

## DR-20261110-11 — Siege lanes in Quick Battle: the wall, the sortie and the gun
- **Change:** A garrison stands in two lanes: infantry on the wall, horse and artillery behind it. Only RNG ≥ 2 regiments can strike a wall at all, so a melee-only besieger is turned aside and cannot silence the battery. The wall scales the blow by its damage reduction (75/55/40%) before lane casualties; only artillery's share of the besiegers (`blow × artillery / besiegers`) reaches behind the parapet. A sortie — the defender's Assault while garrisoned — lets every defender strike but exposes the garrison for the round, and a garrison holding the wall strikes only with its ranged regiments. Guns are shot at first by ranged fire and a standing gun spends the blow before the lanes; every gun lost by battle's end lowers the fort one level. The plate reports lanes, gun type and loss, sorties, per-type losses and the breach.
- **Impact:** [siege-mechanics](siege-mechanics) § Quick Battle lanes (new); [quick-battle](quick-battle) § Emplaced fort artillery; `scripts/rules/siege_lanes.gd` (new), `quick_battle_actions.gd`, `quick_battle.gd`, `army_combat.gd`, `regiment_catalog.gd`, `scripts/ui/{quick_battle_copy,quick_battle_overlay,army_panel}.gd`, `scripts/audio/{audio_events,map_soundtrack}.gd`, `tests/test_siege_lanes.gd`, `tests/test_quick_battle_rules.gd`, `docs/{forts,armies,audio}.md`.
- **Record:** [DR-20261110-11](dr-20261110-11)

## DR-20261110-10 — Trade words on the world price: pacts, boycotts, subsidy steps
- **Change:** Favoured trading pacts (GP–GP, embassy, AI accepts at 65+) publish crown-wide terms of 95% imports / 105% exports for both crowns; a colonial boycott cancels the target's subsidies to the issuer's colony Tribes, bars further aid or subsidies there and worsens the target's terms 10%; a subsidy's 5–20% step lands on the commodities the subsidised court's provinces produce (imports p% dearer, exports p% cheaper). War severs subsidies both ways, the pact and boycotts either way. The court renders a TRADE TERMS block with plain-language effects and per-order hints; the ledger prints the rate above adjusted prices.
- **Impact:** [diplomacy](diplomacy) § Diplomatic Order Types, § GP–Tribe (Boycott); [world-market](world-market) § Favored Trading Partner, § Subsidy price adjustment (Current product); `scripts/rules/diplomacy_trade.gd` (new), `diplomacy_catalog.gd`, `diplomacy_state.gd`, `diplomacy_rules.gd`, `diplomacy_orders.gd`, `diplomacy_history.gd`, `world_market.gd`, `scripts/save/save_court.gd`, `scripts/map/map_play_diplomacy.gd`, `scripts/ui/{court_trade,diplomacy_panel,ledger_market}.gd`, `tests/test_diplomacy_trade.gd`, `docs/{diplomacy,economy}.md`.
- **Record:** [DR-20261110-10](dr-20261110-10)

## DR-20261110-09 — Deeds yet to run and spices in the crown's hand
- **Change:** A tile bought from a Minor or Tribe pays its owner the bootstrap level-1 yield straight into the treasury at market price each extraction (no row, no hold, no prospecting gate on the first extraction) and a named turn-summary line; `spices` is an advanced good at a fixed 50 that trades on the world market and also clears with the riches, so it is never dead stock.
- **Impact:** [world-market](world-market) § Tradeable commodities, § Touch points with purchased tiles, § Minor and tribe auto-sell, acceptance rows; [commodity-catalog](commodity-catalog) § Riches and treasury; `scripts/rules/deed_income.gd` (new), `commodity_catalog.gd`, `economy_controller.gd`, `tests/test_economy_rules.gd`, `docs/economy.md`.
- **Record:** [DR-20261110-09](dr-20261110-09)

## DR-20261110-08 — The courts sell direct: Minor and Tribe market offers
- **Change:** Every Minor Nation and Tribe publishes its unspent harvest each turn as one ledger row per tradeable commodity (bootstrap level-1 yield, no riches, no capital grain), only in regions where the crown holds land, at 25% under the world price; a direct purchase spends the buyer's cargo holds and treasury, fills stock, is booked as the turn's import for price discovery and naval interception, and pays the seller's purse into the treasury sink. Unsold rows expire with the turn and the book is saved with the campaign; the auction's priority tiers, first right of refusal, subsidy steps, relation tiebreaks and AI bids stay deferred.
- **Impact:** [world-market](world-market) § Minor and tribe auto-sell; `scripts/rules/minor_market.gd`, `world_market.gd`, `scripts/economy/economy_controller.gd`, `scripts/ui/{ledger_market,economy_panel,hud_panels,ledger_text}.gd`, `tests/test_economy_rules.gd`, `tests/test_economy_screen.gd`, `docs/economy.md`.
- **Record:** [DR-20261110-08](dr-20261110-08)

## DR-20261110-07 — The spy's despatch: what a shadowed court reveals
- **Change:** A rival Great Power observed by the crown's Spies at the close of a turn grants one digest of up to eight lines: its own diplomatic act, the land battles it attacked or defended in (captures read from both sides), its squadron actions, and the technologies it finished. Every named court is masked to the viewer's contacts ("Unknown faction"); a Spy killed or turned that turn reports nothing. The digest arrives as a toast and the same lines stay in the session, so the court panel shows **COURT REPORTS** under the crown's chronicle until the next turn replaces it — last turn only, derived, no save field.
- **Impact:** [civilian-units](civilian-units) § Spy, § Playable slice, § Deferred; `scripts/map/map_play_spies.gd`, `scripts/session/play_session.gd`, `scripts/ui/court_reports_panel.gd`, `scripts/ui/{diplomacy_panel,diplomacy_hud}.gd`, `scripts/map/map_play_diplomacy.gd`, `tests/test_court_reports.gd`, `tests/test_espionage.gd`, `docs/espionage.md`.
- **Record:** [DR-20261110-07](dr-20261110-07)

## DR-20261110-06 — The chart opens mid-age: advanced starts in this product
- **Change:** Game setup offers `turns50`/`turns100` on any generated world: the published tier tables (turn and calendar, 20k/40k treasury, 16 peasants + 4 apprentices, the fixed 23/45 tech lists, civilian totals, 6/12 balanced regiments, 1/6 cargo galleons, Consulates/Embassies), the human court's inherited New World chart, up to six contiguous Tribe provinces per Great Power split evenly when the map is too small (a Tribe keeps a province and its capital), the tier share of prospecting, level-1 estates with roads to the province town, round-robin Minor Nation deeds, and a 20-turn larder so the preset workforce does not strike. The CT locked-profile gate does not apply; rival fog exploration stays deferred.
- **Impact:** [advanced-starts](advanced-starts) § Current product, § Config; `scripts/rules/advanced_start.gd`, `advanced_world.gd`, `advanced_estates.gd`, `scripts/map/map_play_advanced.gd`, `scripts/session/game_config.gd`, `play_session.gd`, `scripts/ui/game_setup_screen.gd`, `scripts/map_screen.gd`, `scenes/main.gd`, `scripts/save/save_codec.gd`, `tests/test_advanced_start.gd`, `docs/advanced-start.md`.
- **Record:** [DR-20261110-06](dr-20261110-06)

## DR-20261110-05 — The dossier reads acts, not intentions
- **Change:** The court dossier reads the append-only chronicle on demand: only the subject's own observable acts count, each weighted toward one or more hidden agendas (war 2, +1 against a smaller court; war on a former ally 4; alliance broken 3/1; call to arms refused 2; intervention 2; peace 2; alliance, accepted offer and aid 1; Join Empire 1), with the dossier's own bands and confidence, a best guess at 3+, the newest 50 kept, and `tech_thief` left Unknown while spy evidence stays retired. Strength is the public province count, so the reading implies no private order of battle.
- **Impact:** [ai-dossier](ai-dossier) § Playable slice, [hidden-agendas](hidden-agendas) § Playable slice; `scripts/rules/intel_dossier.gd`, `scripts/ui/court_dossier.gd`, `scripts/ui/diplomacy_panel.gd`, `tests/test_intel_dossier.gd`, `tests/test_diplomacy_panel.gd`, `docs/intel-dossier.md`, `docs/diplomacy.md`, `docs/ai.md`.
- **Record:** [DR-20261110-05](dr-20261110-05)

## DR-20261110-04 — The court speaks: voiced outcomes and envoy moods
- **Change:** Rival courts speak their acts in authored period lines under stable `DialoguePoint/<category>/<situation>` keys, filled only with masked `{speaker}`/`{other}` names and picked by a stable hash of (turn, speaker, viewer, point). War, peace, alliances, overtures, calls to arms, intervention, proposals and first contact are voiced; bookkeeping is not, and a quiet court keeps a standing word by relation band. A waiting proposal's face follows the documented mood machine, with the stall read off the queued turn and offer quality as the relation surplus over the offer's own requirement.
- **Impact:** [dialogue-and-mood](dialogue-and-mood), [dialogue-management](dialogue-management), [dialogue-content-and-yarn](dialogue-content-and-yarn) § Playable slice; `scripts/rules/dialogue_catalog.gd`, `dialogue_mood.gd`, `dialogue_events.gd`, `diplomacy_proposals.gd`, `scripts/ui/diplomacy_panel.gd`, `court_prompts.gd`, `tests/test_dialogue_rules.gd`, `docs/dialogue.md`.
- **Record:** [DR-20261110-04](dr-20261110-04)

## DR-20261110-03 — The spy's quiet trade: presence and stolen research
- **Change:** A Spy may cross any border without a declaration, holds the charted tiles of the province it shadows (never `unknown`), and each rival Great Power it sits in adds +15% RP to a Low-or-better slot studying a tech that court already knows — once per court, summed across courts, added to Industrial Funding's +20% before a single floor (`rp + floor(rp × percent / 100)`). The host is the tile owner, so a purchased deed counts. `counter_spy` and court reports stay deferred.
- **Impact:** [civilian-units](civilian-units) § Spy, § Playable slice, [tech-tree](tech-tree) § Research Model; `scripts/rules/spy_networks.gd`, `civilian_movement.gd`, `research_turn.gd`, `economy_turn.gd`, `civilian_catalog.gd`, `scripts/economy/economy_controller.gd`, `scripts/map/map_play_espionage.gd`, `map_play_turn.gd`, research/civilian panels, tests, `docs/civilians.md`, `docs/technology.md`.
- **Record:** [DR-20261110-03](dr-20261110-03)

## DR-20261110-02 — Rivals take the war across the water
- **Change:** With no war on its own border and a lawful far shore (a declared enemy's, or a Tribe's — no declaration needed), a Great Power detaches what its hulls can carry (one regiment keeps the seat), docks, boards, crosses a Passage and marks a Beachhead on the best coast it can beat by `military.attack_margin_pct` over walls, then lands the next turn; with no stormable coast it puts the army ashore on its own nearest colony. One step a turn, all through `NavalTransport`, `NavalMovement`, `FleetSortie` and `WarpTravel`; `DiplomacyRules.invadable` is the shared lawful-coast query.
- **Impact:** [ai-architecture](ai-architecture) § Naval policy, [factions](factions) § Tribe; `scripts/ai/ai_invasion_planner.gd`, new `ai_sea_route.gd`, `scripts/map/map_play_invasion_ai.gd`, `map_play_turn.gd`, `ai_turn_log.gd`, `scripts/rules/diplomacy_rules.gd`, `map_play_armies.gd`, `map_play_beachhead.gd`, `tests/test_ai_invasion.gd`, `docs/ai.md`.
- **Record:** [DR-20261110-02](dr-20261110-02)

## DR-20261110-01 — The capital chart: the player seats the court
- **Change:** A new game opens on a capital chart of the generated Old World; the human crown confirms or overrides its auto-chosen seat before turn 1 (owned sea-bound province + any of its land tiles, select-then-convert, ports/roads per § Capital Setup, town level 4, old seat keeps its town at 1). The world generated for the chart is the world the campaign plays, and the seat tile and seaboard ports join the save.
- **Impact:** [capital-choice-phase](capital-choice-phase) § Player choice, [game-setup](game-setup) § Capital-Choice Phase, [capital-and-connectivity](capital-and-connectivity) § Capital province town development, [campaign-persistence](campaign-persistence) § Snapshot contract; `scripts/rules/capital_choice.gd`, new `capital_ports.gd`, `scripts/save/save_world.gd`, `scripts/ui/capital_choice_screen.gd`, `scenes/capital_choice.tscn`, `scripts/map/capital_seat_marker.gd`, `scenes/main.gd`, `tests/test_capital_choice.gd`, `test_capital_seat_screen.gd`, `test_menu_flow.gd`, `test_save_world.gd`, `tools/e2e_smoke.gd`, `docs/capital-choice.md`.
- **Record:** [DR-20261110-01](dr-20261110-01)

## DR-20261109-23 — The court chronicle: outcomes, not numbers
- **Change:** The court panel shows the selected pair's diplomatic history under its orders — newest first, stamped `Year Y (Turn N)`, undiscovered parties masked as "Unknown faction", resolutions only (prompts and bookkeeping stay in the raw log) and never a relation number. The stored log is unbounded, a war that clears an overture records it, standing aside records the aggressor, and a colony whose suzerain leaves play records its release.
- **Impact:** [diplomacy](diplomacy) § Diplomatic History (§ The court chronicle); `scripts/rules/diplomacy_history.gd`, `diplomacy_state.gd`, `diplomacy_rules.gd`, `intervention.gd`, `scripts/ui/diplomacy_panel.gd`, `diplomacy_history_panel.gd`, `tests/test_diplomacy_history.gd`, `tests/test_diplomacy_panel.gd`, `tests/impact_map.toml`, `docs/diplomacy.md`.
- **Record:** [DR-20261109-23](dr-20261109-23)

## DR-20261109-22 — Rival colonisation, town roads, parity and market trade
- **Change:** Rivals now send an idle Explorer (or Builder for overseas land) by squadron through a Passage and land on the far coast; Engineers connect every province town to the capital network on the shortest owned path; Minor land regiments upgrade in place to the strongest Great Power's era after movement; and each court sells above its reserve plus production inputs and bids short build inputs on free holds, with per-crown cargo accounting.
- **Impact:** [ai-architecture](ai-architecture); `scripts/ai/ai_colonisation_planner.gd`, `ai_town_roads.gd`, `ai_market_planner.gd`, `scripts/rules/military_parity.gd`, `scripts/map/map_play_colonisation_ai.gd`, `map_play_economy_ai.gd`, `map_play_turn.gd`, `world_market.gd`, `trade_cargo.gd`, `tests/test_ai_colonisation.gd`, `test_ai_town_roads.gd`, `test_ai_market.gd`, `test_military_parity.gd`, `docs/ai.md`.
- **Record:** [DR-20261109-22](dr-20261109-22)

## DR-20261109-21 — The full-AI observer: drive loop, campaign bound and metrics
- **Change:** An empty human slot set runs every Great Power on the shipped planners through the same order pipeline, keeping the standard new-game start; no consent decision queues, battles auto-resolve, a fallen AI crown is removed like a rival, and an observer campaign is endless by default with military victory still ending it. One merged trace per resolved turn feeds a live dashboard and a headless JSONL/summary export; per-crown metrics cover provinces and victory progress, power and rank, forces, ledger, wars and last-turn orders.
- **Impact:** [AI architecture](ai-architecture) § Full-AI observer, [turn-trace-interpretation](turn-trace-interpretation) § Observer export, [game-setup](game-setup) § Human/AI slot assignment; `PlaySession.observer_mode`, `scripts/ai/ai_turn_log.gd`, `scripts/map/map_play_observer.gd`, `scripts/ui/ai_observer_panel.gd`, map play adapters, `tools/ai_vs_ai.gd`, `tests/test_ai_observer.gd`.
- **Record:** [DR-20261109-21](dr-20261109-21)

## DR-20261109-20 — Rivals fill their research slots
- **Change:** After each rival economy resolves, every empty `ResearchState` slot is filled from `researchable()`; score combines the personality domain weight on the tech category, the court's store shortfall on capped commodities, and a war bonus on military/naval branches, with era then id as tie-breaks; `research.funding_index` picks the funding preset. Dead caps are skipped and discovery techs wait for a reveal.
- **Impact:** [ai-architecture](ai-architecture), [economy-planner](economy-planner), [ai-parameter-registry](ai-parameter-registry); `scripts/ai/ai_research_planner.gd`, `ai_parameter_registry.gd`, `scripts/map/map_play_economy_ai.gd`, `tests/test_ai_rules.gd`, `docs/ai.md`, `docs/technology.md`.
- **Record:** [DR-20261109-20](dr-20261109-20)

## DR-20261109-19 — Rival planner scores and ties
- **Change:** Fixes the arithmetic behind DR-20261109-14: production deficits are multiplied by the recipe weight (build inputs add one more weight), Builder estates add `improvement_weight` plus shortfall × 10 and 10 more on unimproved tiles, Engineer and rail scores stack the documented bonuses, and candidates tie-break by score → row-major tile → action name. Work may still target a tile the unit is not on (civilian-units § Work Types); only an idle Explorer walks toward an unprospected mineral.
- **Impact:** [economy planner](economy-planner), [civilian work planner](civilian-work-planner); `scripts/ai/ai_economy_planner.gd`, `ai_civilian_planner.gd`, `tests/test_ai_rules.gd`.
- **Record:** [DR-20261109-19](dr-20261109-19)

## DR-20261109-18 — Town development and production depth
- **Change:** Every province stores a town tile; Builders raise town development 1→4 with `national_bureaucracy` (interim improvement-table cost). Extraction now caps by path-transport bottleneck, scrub-forest timber terrain cap and the published town rule, and town levels 2/4 add the manufacturing bonus from town-connected raw.
- **Impact:** [extraction-and-improvements](extraction-and-improvements), [capital-and-connectivity](capital-and-connectivity); `scripts/rules/land_connectivity.gd`, `terrain_caps.gd`, `town_industry.gd`, `civilian_work.gd`, `extraction.gd`, `scripts/map/map_generator.gd`, `tests/test_economy_rules.gd`, `test_civilian_field_rules.gd`, `test_map_generator.gd`.
- **Record:** [DR-20261109-18](dr-20261109-18)

## DR-20261109-17 — Colonists sail, colonies ship: overseas civilians and cargo
- **Change:** Civilians board a squadron in port (one per hull, never with troops), cross passages, and land at the port province or a coastal tile beside the zone (Explorers/Merchants anywhere, others on crown land); a landing reveals the tile and its orthogonal neighbours and a sunk squadron drowns its passengers. The home squadron may sortie, giving up its holds until it moors again. Colonial yield ships on those holds before trade, richest commodity first; undelivered tonnage stays abroad and the ledger names the reservation.
- **Impact:** [civilian-units](civilian-units) § Overseas deployment, [ships-and-naval](ships-and-naval) § Home Fleet, § Naval transport, [extraction-and-improvements](extraction-and-improvements) § Flow to Stockpile, [world-market](world-market) § Cargo; `scripts/rules/{civilian_voyage,fleet_sortie,economy_overseas}.gd`, `civilian_state.gd`, `fleet_state.gd`, `naval_transport.gd`, `visibility.gd`, `trade_cargo.gd`, `scripts/map/{civilian_voyage_map,map_play_civilian_voyage}.gd`, fleet/civilian layers, `scripts/economy/economy_controller.gd`, `scripts/ui/{fleet_crew_section,fleet_panel,hud_panels,ledger_text}.gd`, new and extended tests, `docs/civilians.md`, `docs/fleets.md`, `tools/e2e_smoke.gd`.
- **Record:** [DR-20261109-17](dr-20261109-17)

## DR-20261109-16 — Stations, interception, retreat and cargo raids
- **Change:** Sea-going squadrons take Patrol, Blockade or Defend as a station (spending the move); patrol/blockade interception uses the documented chance and a deterministic roll to set the attacker; a beaten side with safe adjacent water may retreat; hostile stations in home waters raid this turn's imports, with escorts reducing the chance.
- **Impact:** [ships-and-naval](ships-and-naval) § Missions and Movement, § Naval Combat Resolution, § Trade and Transport Interception; `scripts/rules/{fleet_missions,naval_interception,naval_retreat,naval_raid}.gd`, `scripts/map/{map_play_fleet_missions,map_play_raids}.gd`, `scripts/ui/fleet_mission_section.gd`, `tests/test_{fleet_missions,naval_interception,naval_retreat,naval_raid}.gd`, `docs/naval-missions.md`.
- **Record:** [DR-20261109-16](dr-20261109-16)

## DR-20261109-15 — Minor and Tribe home defence
- **Change:** At war, when a hostile army stands on a Minor Nation's or Tribe's province, it detaches a relief column from the Home Army (one regiment keeps the seat) and marches it onto an invaded province through `ArmyMovement`; the capital is relieved first, only one column exists at a time, and the column only enters land the faction owns.
- **Impact:** [AI architecture](ai-architecture); `scripts/ai/ai_defense_planner.gd`, `scripts/map/map_play_army_ai.gd`, `tests/test_ai_defense.gd`, `docs/ai.md`.
- **Record:** [DR-20261109-15](dr-20261109-15)

## DR-20261109-14 — Rival economies and civilian work
- **Change:** Each Great Power keeps a starting `PlayerEconomy` and runs Extraction → Riches → Consumption → Production each turn; production scores by stock deficit and allocates whole runs under labour/inputs, recruitment trains the highest affordable tier, and one `CivilianWork`-validated order per idle rival civilian covers improvements, roads, ports, forts, prospecting and rail, with training capped.
- **Impact:** [economy planner](economy-planner), [civilian work planner](civilian-work-planner), [AI architecture](ai-architecture); `scripts/ai/ai_economy_planner.gd`, `ai_civilian_planner.gd`, `ai_state.gd`, `scripts/map/map_play_economy_ai.gd`, `scripts/rules/economy_turn.gd`, `tests/test_ai_rules.gd`, `docs/ai.md`.
- **Record:** [DR-20261109-14](dr-20261109-14)

## DR-20261109-13 — A beachhead is one squadron's landing site
- **Change:** A sea-going squadron marks a hostile coastal province bordering its sea zone (spending its move/mission); the marker opens on the following turn, the squadron's carried army may land there and consumes it, and an unused marker expires at the end of that turn.
- **Impact:** [ships-and-naval](ships-and-naval) § Missions and Movement, § Naval transport, § Naval Combat; `scripts/rules/naval_transport.gd`, `fleet_state.gd`, `naval_movement.gd`, `scripts/map/map_play_beachhead.gd`, `map_play_fleets.gd`, `map_play_turn.gd`, `ship_layer.gd`, `scripts/ui/fleet_mission_section.gd`, `fleet_panel.gd`, `hud_panels.gd`, `tests/test_naval_movement.gd`.
- **Record:** [DR-20261109-13](dr-20261109-13)

## DR-20261109-12 — The home squadron follows the court
- **Change:** A reassigned seat re-moors the crown's in-port home squadron with the court (merging into a squadron already there); an inland seat instead leaves it to sort out of the lost port, and the crown has no home fleet until it seats on a coast.
- **Impact:** [ships-and-naval](ships-and-naval) § Ports that change hands, § Home Fleet; [capital-and-connectivity](capital-and-connectivity) § Capital loss and reassignment; `scripts/rules/naval_port_loss.gd`, `scripts/map/fleet_port_settlement.gd`, `scripts/map/ship_layer.gd`, `scripts/map/map_play_armies.gd`, `tests/test_naval_port_loss.gd`, `test_fleet_orders.gd`.
- **Record:** [DR-20261109-12](dr-20261109-12)

## DR-20261109-11 — A captured port: the squadron sorts out, never taken in harbour
- **Change:** A squadron caught in port when its province changes hands sorts out to the lowest-id bordering sea zone with every hull and its move spent (fighting in the same phase's naval combat), is scuttled only when no sea zone exists, and never transfers to the conqueror.
- **Impact:** [ships-and-naval](ships-and-naval) § Ports that change hands (new), § Acceptance Criteria; `scripts/rules/naval_port_loss.gd`, `scripts/map/fleet_port_settlement.gd`, `scripts/map/ship_layer.gd`, `scripts/map/ship_markers.gd`, `scripts/map/map_play_armies.gd`, `tests/test_naval_port_loss.gd`, `test_fleet_orders.gd`, `tests/impact_map.toml`.
- **Record:** [DR-20261109-11](dr-20261109-11)

## DR-20261109-08 — Naval transport: armies sail with the squadron
- **Change:** A field army may board a squadron in port (one regiment per hull), sail, cross passages, and land on an owned coastal province bordering its sea zone; boarding/landing spend the army's march, a sunk squadron drowns its troops, and hostile landings still need a Beachhead.
- **Impact:** [ships-and-naval](ships-and-naval) § Naval transport (armies), [military-armies](military-armies) § Movement and attacks; `scripts/rules/naval_transport.gd`, `fleet_state.gd`, `army_state.gd`, `scripts/map/army_transport.gd`, `army_layer.gd`, `ship_layer.gd`, `scripts/map/map_play_*.gd`, army/fleet panels, `tests/test_naval_movement.gd`.
- **Record:** [DR-20261109-08](dr-20261109-08)

## DR-20261109-07 — Rival peace offers to the human court
- **Change:** At war with the human court and below the base war desire, a rival AI court queues a white peace instead of signing one; accepting ends the war for that same turn with no border changes, refusing changes nothing, and either answer starts a 3-turn peace-offer cooldown.
- **Impact:** [diplomacy](diplomacy) § Court proposals; `scripts/rules/diplomacy_rules.gd`, `diplomacy_proposals.gd`, `scripts/ai/**`, `scripts/map/map_play_turn.gd`, `scripts/ui/court_prompts.gd`, `scripts/save/save_codec.gd`.
- **Record:** [DR-20261109-07](dr-20261109-07)

## DR-20261109-06 — AI court proposals: overtures and alliances the human answers
- **Change:** A rival AI court may queue one Non-Aggression Pact (next cost-free overture) or Allied-band formal-alliance proposal for the human court; the turn suspends until Accept or Refuse, the proposing rival pays, and the 2-turn improve-relations cooldown starts at the answer.
- **Impact:** [diplomacy](diplomacy) § GP AI policy; `scripts/rules/diplomacy_proposals.gd`, `diplomacy_rules.gd`, `diplomacy_state.gd`, `scripts/ai/**`, `scripts/ui/court_prompts.gd`, `diplomacy_panel.gd`, `scripts/map/**`, `scripts/save/save_codec.gd`.
- **Record:** [DR-20261109-06](dr-20261109-06)

Newest-first log of design clarifications. Each line references a [Design Record](design-records) ID.

Format per entry:

```text
## DR-YYYYMMDD-NN — Short title
- **Change:** one sentence
- **Impact:** wiki pages + systems touched
- **Record:** [DR-YYYYMMDD-NN](dr-YYYYMMDD-NN)
```

---

## DR-20261109-05 — Great Power defeat: terminal fall ends that crown
- **Change:** A Great Power is defeated on terminal fall only (capital lost and no reassignment seat left); human fall ends the session with a defeat plate, AI fall removes that crown and play continues; military victory and calendar end stay.
- **Impact:** [victory](victory), [capital-and-connectivity](capital-and-connectivity) § Great Power fall, [campaign-persistence](campaign-persistence); code deferred (wiki-only).
- **Record:** [DR-20261109-05](dr-20261109-05)

## DR-20261109-04 — Voyages into the New World: landfall, exploration, and what never crosses
- **Change:** New World land stays `unknown` until `explore`, a landing (one tile plus its neighbours), a ship's coastal ring, or ownership reveals it; Explorer/Spy presence only holds already-charted tiles, `prospect` reveals nothing, and discovery techs stay regional.
- **Impact:** [fog-and-exploration](fog-and-exploration) § New World arrival and what never crosses, § Visibility Levels, § Prospecting, § Explorer vs Spy; [civilian-units](civilian-units) § Spy; `scripts/rules/visibility.gd`, `civilian_movement.gd`, `map_play_turn.gd`, `tests/test_visibility.gd`.
- **Record:** [DR-20261109-04](dr-20261109-04)

## DR-20261109-03 — Merchant cargo: the home fleet pays the freight
- **Change:** World-market imports spend one hold per unit bought from the merchant hulls of the crown's home squadron in port at its seat (0 holds with no home fleet, no carry-over, sales free); the opening muster moors a Fluyte there, and the ledger names holds and locks Buy when full.
- **Impact:** [ships-and-naval](ships-and-naval) § Cargo holds and capacity, § Home Fleet; [world-market](world-market) § Cargo; `scripts/rules/trade_cargo.gd`, `world_market.gd`, `scripts/map/fleet_muster.gd`, `ship_layer.gd`, `economy_controller.gd`, `economy_panel.gd`, `tests/test_trade_cargo.gd`.
- **Record:** [DR-20261109-03](dr-20261109-03)

## DR-20261109-02 — A captured capital: the court moves, or the crown falls
- **Change:** A captured capital re-seats its crown at the first seaboard owned province (else inland) of the original region, nearest tile to the province centre, Great Power town development 4; a crown with nothing left in that region falls, its provinces in every region passing to the conqueror and its force and dealings leaving play.
- **Impact:** [capital-and-connectivity](capital-and-connectivity) § Capital loss and reassignment; `scripts/rules/capital_loss.gd`, `scripts/map/map_play_armies.gd`, `army_layer.gd`, `ship_layer.gd`, `tests/test_capital_loss.gd`.
- **Record:** [DR-20261109-02](dr-20261109-02)

## DR-20261109-01 — Shedding armies and squadrons: muster, dismissal, breaker's yard
- **Change:** Every regiment or ship takes one peasant at muster and returns it when dismissed or broken up (no refund); dismiss-one/dismiss-all and the breaker's yard are batched Orders-phase orders confirmed once, and the court docket publishes each faction's public regiments, ships, land strength and ship strength.
- **Impact:** [military-armies](military-armies), [military-units](military-units), [ships-and-naval](ships-and-naval), [workers-and-population](workers-and-population); `scripts/rules/army_muster.gd`, `fleet_yard.gd`, `force_standing.gd`, `scripts/map/map_play_force.gd`, `scripts/ui/confirm_button.gd`, army and fleet dossiers.
- **Record:** [DR-20261109-01](dr-20261109-01)

## DR-20261108-06 — Intervention sampling and the human consent gate
- **Change:** An embassy court is offered one intervention choice per war on a Minor/Tribe; the human's choice suspends the turn and can join, stand aside (losing the embassy) or protest (−10, or −5 against Propaganda), while AI courts sample the documented bands with a stable hash of the turn and the three faction ids.
- **Impact:** [diplomacy](diplomacy) § Intervention; `scripts/rules/intervention.gd`, `diplomacy_rules.gd`, `diplomacy_state.gd`, `diplomacy_catalog.gd`, `scripts/save/save_codec.gd`, `scripts/map/map_play_diplomacy.gd`, `scripts/map/map_play_turn.gd`, `scripts/map/map_court_orders.gd`, `scripts/ui/diplomacy_panel.gd`.
- **Record:** [DR-20261108-06](dr-20261108-06)

## DR-20261108-05 — Pace, calendar cap and the campaign-complete plate
- **Change:** The pacing formula stays authoritative (turn 101 is 1700, turn 201 is 1800); a human campaign halts there without military victory as a distinct campaign-complete plate naming the strongest crown; there is no infinite mode at setup; the declared-winner score uses the public order-of-battle strength.
- **Impact:** [turn-time-mapping](turn-time-mapping), [victory](victory), [game-setup](game-setup), [campaign-persistence](campaign-persistence); `scripts/rules/calendar_rules.gd`, `calendar_stop.gd`, `victory_rules.gd`, `scripts/map/map_play_turn.gd`, `scripts/save/save_codec.gd`, `scripts/ui/game_hud.gd`, `scripts/ui/victory_overlay.gd`.
- **Record:** [DR-20261108-05](dr-20261108-05)

## DR-20261108-04 — Forts on the province and the auto-resolve siege
- **Change:** An Engineer's `build_fort` walls the whole province (one turn per level, 1/2/3); auto-resolve sieges soak attacking strength by wall HP, scale defender losses by 1 − damage reduction, and add `guns × (FPN + FPM)` of the defender's emplaced battery quality; a captured fort keeps its level.
- **Impact:** [siege-mechanics](siege-mechanics) § Auto-resolve composite; [civilian-units](civilian-units) § Work Order Summary; `scripts/rules/fort_rules.gd`, `civilian_work.gd`, `army_modifiers.gd`, `army_combat.gd`, `scripts/world/province_state.gd`, `scripts/save/save_codec.gd`, `scripts/ui/province_panel.gd`.
- **Record:** [DR-20261108-04](dr-20261108-04)

## DR-20261108-03 — Decided campaigns and refused loads
- **Change:** A save made after military victory reloads decided (overlay mounted, turns shut); unreadable or newer-format loads are refused with a visible notice and never replace the current campaign.
- **Impact:** [campaign-persistence](campaign-persistence) § Load and resume; [victory](victory); `scripts/save/**`, `scripts/rules/victory_state.gd`, `scripts/map/map_play_setup.gd`.
- **Record:** [DR-20261108-03](dr-20261108-03)

## DR-20261108-02 — Campaign persistence: snapshot contract
- **Change:** One local slot per campaign (5 slots) holds every state a court reads this turn — including AI agendas/cooldowns, leaders, feeding and victory — with documented defaults for legacy fields; saving is player-initiated only (no autosave).
- **Impact:** new [campaign-persistence](campaign-persistence) Game rules page; `scripts/save/**`, `scripts/ai/ai_state.gd`.
- **Record:** [DR-20261108-02](dr-20261108-02)

## DR-20261108-01 — AI diplomacy planner selection and human-court hand-off
- **Change:** one diplomatic order per AI court per turn; `Declare War` needs a legal pair off cooldown, relation at or below the agenda ceiling (default 50) and war desire ≥ 51; low war desire prefers peace; the human always keeps consent decisions.
- **Impact:** [diplomacy](diplomacy) § GP AI policy; `scripts/ai/**`, `scripts/map/map_play_diplomacy.gd`, `docs/ai.md`.
- **Record:** [DR-20261108-01](dr-20261108-01)
