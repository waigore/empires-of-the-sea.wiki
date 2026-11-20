# AI Parameter Registry

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

AI behavior knobs (weights, thresholds, bonuses) should be **data**, not only hardcoded constants—so profiles and future tuning (e.g. search/GA) can vary them without rewriting planners.

Players experience this as different AI “feels” when a profile is selected at setup; the registry is the contract behind that.

## Architecture / implementation

**Registry:** machine-readable catalog of parameter keys with category, type, bounds, and defaults. Categories cover personality thresholds, planner weights, diplomacy scoring, civilian/economy heuristics, etc.

**Profile JSON:** named profile → map of parameter key → value (validated against bounds). Missing keys inherit defaults.

**Seed profiles:** a small blessed set (normal / aggressive / economic) for tools and new-game AI slot overrides ([game setup](game-setup)). **Current product ([DR-20261120-08](dr-20261120-08)):** the new-game screen binds one profile per rival, fixed for the run and saved with the campaign (`AiProfile`).

Lookup at runtime: profile override → registry default. Invalid keys/values rejected at load.

## Posture (current product)

| Key | Category | Bounds | Default | Reads |
|-----|----------|--------|---------|-------|
| `phase.overstretch_fronts` | phase | 1–6 | 2 | Great Power wars at which a court is **overstretched** (`AiPhasePlanner`) |
| `posture.war_boost` | posture | 500–3000 | 1500 | per-mille on the military and naval aims on a war footing (`AiPosture`) |
| `posture.war_expansion` | posture | 100–1500 | 600 | per-mille on the expansion aims at one front |
| `posture.fronts_expansion` | posture | 100–1500 | 400 | per-mille on the expansion aims when overstretched |
| `posture.weight_step` | posture | 0–500 | 150 | per-mille per step of the leader's domain weight away from 2 |
| `posture.floor` | posture | 100–1000 | 200 | the floor no domain is scaled below |
| `posture.earn_income` | posture | 1000–2000 | 1200 | per-mille on the domains that raise coin (`economy`, `expansion`) while the court is on `earn` |
| `posture.earn_defer` | posture | 100–1000 | 800 | per-mille on the domains it can defer (`research`, `civilian`) while it is on `earn` |

The posture group lives in its own module (`AiParameterPosture`) so the registry
stays under the architecture size cap. See
[phase planner architecture](phase-planner-architecture) § Playable slice and
[DR-20261113-15](dr-20261113-15), [DR-20261116-09](dr-20261116-09).

## Victory pressure (current product)

| Key | Category | Bounds | Default | Reads |
|-----|----------|--------|---------|-------|
| `victory.pressure_start` | victory | 0–1000 | 500 | per-mille of the bar at which a court starts pressing (`AiVictoryPressure`) |
| `victory.pressure_regiments` | victory | 0–6 | 2 | extra muster target while it presses |
| `victory.pressure_boost` | victory | 1000–2000 | 1250 | per-mille weight on the military, naval and expansion aims |
| `victory.pressure_war` | victory | 0–100 | 30 | points the war aim carries against a court holding the Old World land the bar counts |

The victory group lives in its own module (`AiParameterVictory`) so the registry
stays under the architecture size cap. See [ai-architecture](ai-architecture)
§ Victory pressure and [DR-20261114-04](dr-20261114-04),
[DR-20261115-04](dr-20261115-04).

## War memory (current product)

| Key | Category | Bounds | Default | Reads |
|-----|----------|--------|---------|-------|
| `diplomacy.war_weariness` | diplomacy | 0–10 | 1 | desire a turn lost at war past the grace (`AiWarMemory.weariness`) |
| `diplomacy.war_weariness_grace` | diplomacy | 0–40 | 12 | turns a war runs free before it tires the court |
| `diplomacy.truce_turns` | diplomacy | 0–60 | 30 | turns a peace holds the pair below its declaration bar |
| `diplomacy.truce_fought_turns` | diplomacy | 0–40 | 6 | war length under which a peace counts as **unfought** |
| `diplomacy.truce_penalty` | diplomacy | 0–100 | 40 | desire a truce takes off a new declaration |
| `diplomacy.peace_refusal_cap` | diplomacy | 0–120 | 24 | ceiling on the peace-offer wait that each refusal doubles toward (`AiDiplomacyPlanner._peace_cooldown`, [DR-20261115-01](dr-20261115-01)) |
| `diplomacy.pointless_window` | diplomacy | 0–30 | 4 | turns a war may take no attack on the enemy before it reads as pointless (`AiWarMemory.pointless`, [DR-20261118-27](dr-20261118-27)) |
| `diplomacy.pointless_step` | diplomacy | 0–60 | 10 | desire a turn a pointless war erodes from the first quiet turn |

The war-memory group lives in its own module (`AiParameterDiplomacy`) so the
registry stays under the architecture size cap. See [diplomacy](diplomacy)
§ Planner selection, [diplomacy-planner](diplomacy-planner) § War desire and
[DR-20261113-25](dr-20261113-25).

## Deferred-aim escalation (current product)

| Key | Category | Bounds | Default | Reads |
|-----|----------|--------|---------|-------|
| `ledger.escalate_turns` | ledger | 1–60 | 2 | turns an aim is deferred without its shortfall shrinking before the escalation answers (`AiDeferral`; #603 — two, because a bank that is progressing restarts the stall at one on every new-low turn, and the bar at one answered the fill's own progress, #995) |
| `ledger.blocked_turns` | ledger | 2–200 | 40 | turns of stall past which the trace names the aim with its reason (the claim stands) |

The escalation lives in `AiDeferral` (`scripts/ai`); its acting lever is the
money goal's re-route. See [ai-architecture](ai-architecture) § Money first and
[DR-20261114-14](dr-20261114-14).

## Civilian staff (current product)

| Key | Category | Bounds | Default | Reads |
|-----|----------|--------|---------|-------|
| `civilian.work_per_staff` | civilian | 2–100 | 10 | queued work turns per extra staff of a type — the desired staff is the work queue, there is no cap (`AiCivilianPlanner._staff_targets`) |
| `civilian.explorer_target` | civilian | 0–10 | 3 | Explorers the college keeps over the work queue — one sails the voyage, the rest prospect the crown's land |
| `civilian.engineer_target` | civilian | 0–10 | 2 | Engineers the college keeps for the province network |
| `civilian.need_target` | civilian | 0–200 | 20 | the shortage weight a store earns (`AiBuilderWork`) |
| `civilian.improvement_weight` | civilian | 0–1000 | 40 | base weight of an improvement site |
| `civilian.prospect_weight` | civilian | 0–1000 | 60 | weight of a prospect order |
| `civilian.merchant_weight` | civilian | 0–1000 | 75 | weight of a deed the court could sign |
| `civilian.road_weight` | civilian | 0–1000 | 50 | weight of a road |
| `civilian.port_weight` | civilian | 0–1000 | 45 | weight of a port |
| `civilian.fort_weight` | civilian | 0–1000 | 30 | weight of a fort at war |
| `civilian.spy_weight` | civilian | 0–1000 | 70 | weight of a spy posting |
| `civilian.town_road_weight` | civilian | 0–1000 | 55 | weight of a town-per-province road |
| `civilian.hospital_weight` | civilian | 0–1000 | 30 | weight of a province hospital |
| `civilian.town_upgrade_weight` | civilian | 0–1000 | 45 | weight of a town upgrade |

`civilian.max_civilians` is **removed** ([DR-20261115-01](dr-20261115-01)): the
staff a court trains is its work queue, and the hire price is the bound. The
civilian group lives in its own module (`AiParameterCivilian`) so the registry
stays under the architecture size cap. See
[civilian-work-planner](civilian-work-planner) § The staff.

## Related

- [AI profile overrides](ai-profile-overrides)
- [AI personalities](ai-personalities)
- [Game setup](game-setup)
