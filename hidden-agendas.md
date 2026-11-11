# Hidden Agendas

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Each AI Great Power gets **one secret agenda** at game start. It stays fixed, is assigned **deterministically** from seeds, **modifies decisions** (not only flavour text), and is **discoverable** only via evidence → dossier suspicion—never by reading the true value.

| Id | Player-facing behavior |
|----|------------------------|
| warmonger | Prefers attacking weaker neighbors; breaks peace early; army over economy |
| isolationist | Declines/cancels alliances; minimal trade; inward focus |
| backstabber | Hits allies when weak; keeps relations high before striking |
| tech_thief | Heavy espionage / tech catch-up posture |
| peacemaker | Early peace; intervenes; defensive alliances |
| envy | Mirrors the human’s builds/objectives; may attack if the human pulls ahead |

Modifiers touch war declaration thresholds and target bonuses, peace acceptance, alliance acceptance, treaty breaking, boycotts, and some build/order preferences—always on top of personality, never bypassing hard diplomacy legality (relations, cooldowns, legal orders).

## Architecture / implementation

**Assignment:** `agendaSeed[P] = hash(globalGameSeed, aiSeed[P])` → one of six ids (may repeat if >6 AIs). Store in game state.

**Suspicion:** Evidence rules add points per `(observer, subject, agendaType)` from observable acts (weaker-neighbor wars, peace offers, CTA refusals, envy mirrors, etc.). Bands match the dossier. Same actions → same evidence.

**Scoring hooks (seed defaults):** e.g. warmonger declare-war max relation 70 vs peacemaker 30; backstabber ally-target bonus; break-alliance / boycott scores adjusted by agenda treaty-breaking and inverted alliance/peace modifiers plus personality tendencies.

CT seed: tech-thief “steal tech” spy evidence was retired with that work order; envy mirrors research and extraction builds within a short window.

## Playable slice

Suspicion is computed from the court chronicle ([DR-20261110-05](dr-20261110-05)): war declarations (heavier against a smaller court), wars on former allies and broken alliances, refused calls to arms, interventions, white peace, alliances, answered offers, aid and Join Empire each add points to one or more agendas. `tech_thief` reads only through espionage: a study the court finished while your spy watched is +2 ([DR-20261110-25](dr-20261110-25)). The dossier shows the bands, the best guess, one timeline per agenda and every observation; the dossier never reads `agendaSeed`.

A court also lets a veiled word slip about its own motive — one line in seven turns, in its own voice and never naming the agenda — but only once the dossier already reads that motive as **Likely**; before that it keeps its counsel ([DR-20261111-19](dr-20261111-19)). Flavour confirms evidence; it never hands out the answer.

## Related

- [AI personalities](ai-personalities)
- [AI dossier](ai-dossier)
- [Diplomacy planner](diplomacy-planner)
- [AI architecture](ai-architecture)
