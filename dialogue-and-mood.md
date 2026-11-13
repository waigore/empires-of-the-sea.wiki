# Dialogue and Mood

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

AI emits **structured dialogue and mood signals**; presentation (text, portraits) is a client concern. Categories:

- **diplomatic** — war, peace, alliance, trade, warnings, demands, tone lines
- **reactive** — responses to player acts (border forts, attacks on allies/minors/tribes, first tech, spies caught/defected, …)
- **event** — battle results, era change, tech discovered, capital threatened, colony founded
- **agenda** — optional hidden-motivation flavour
- **negotiation** — deal-making beats (opening, counter, accept/reject)

Portrait moods (signal only): considering, pleased, gracious, calculating, skeptical, impatient, irritated, dismissive. Used heavily in negotiation; optionally from relation/events otherwise.

Selection is **deterministic** given game state + dialogue seed.

## Architecture / implementation

**DialogueEvent** fields: `leaderId` (speaker faction/leader), `category`, `situation`, optional `mood`, `era`, `variables` (province ids must be prefixed `regionId|localId`—see [world-model identity](world-model-identity)).

**Mood machine (negotiation):** inputs `stallCounter` and `offerQualityDelta` (−1…1). High stalls → impatient/skeptical; strong positive delta → pleased/gracious; strong negative → irritated/dismissive; else calculating/considering. Ties broken by dialogue seed. Default open mood: considering.

**Seeding / cadence:** each Great Power holds a dialogue seed of its own, from
the AI seed hierarchy — `seed_for(gameSeed, court)`. A court's optional agenda
comment lands on the turns where `(turn + seed) % 7 == 0`, so every court speaks
once in seven turns on a phase of its own; the turn is added to the seed because
the bare `dialogueSeed % 7` is constant for a fixed seed
([DR-20261111-19](dr-20261111-19)).

**Reactive gate example:** `attack_on_ally` requires a **formal alliance** treaty—not merely a high informal relation band.

## Playable slice (Empires of the Sea code)

| Area | Shipped | Notes |
|------|---------|-------|
| Categories | diplomatic, reactive, negotiation, event, agenda | `agenda` ships as a veiled comment on a seven-turn cadence, only after the reader's dossier reads the motive as Likely ([DR-20261111-19](dr-20261111-19)); era change stays deferred (no era model) |
| Battle beats | Yes — field, siege and sea verdicts | The court that read the verdict speaks it; a standoff or withdrawal with no verdict stays silent ([DR-20261111-01](dr-20261111-01)) |
| Home-front beats | Yes — a finished study, a host at the seat, a colony | The watching rival, the strongest hostile host and the colonised Tribe speak; only the recording crown reads them ([DR-20261111-08](dr-20261111-08)) |
| Agenda beats | Yes — one veiled line in seven turns | The court hints at its own motive and never names it; silent until the reader's dossier reads it as Likely, and the weakest word of the turn ([DR-20261111-19](dr-20261111-19)) |
| Portrait moods | all eight | Face only; no portrait art yet |
| Mood machine | Negotiation (rival proposals) | Stall = turns since queued; quality = relation surplus over the offer's own requirement; seed breaks ties ([DR-20261110-04](dr-20261110-04)) |
| Determinism | Stable hash of (turn, speaker, viewer, point) | Same words and face after a save; no RNG |
| Speaker | The other court in the pair | The reader never speaks |
| Presentation | Court panel `THEIR ENVOY · <MOOD>`; proposal banner | Non-blocking, one line per refresh |

Content lives in `scripts/rules/dialogue_catalog.gd` (the pair beats), the
episodes in `dialogue_episodes.gd` and the six veiled agenda points in
`dialogue_agenda_lines.gd`; the cadence and evidence gate sit in
`dialogue_agenda.gd`, the mood machine in `dialogue_mood.gd`, the binding in
`dialogue_events.gd`. The five standing points are authored as a Yarn script in
`dialogue_yarn.gd` and read by the `yarn_*` runtime, and every variant answers to
a locale key through `dialogue_locale.gd`: the runtime, the script authorship and
the keys ship ([DR-20261113-01](dr-20261113-01)); **English is the only supported
language** — lookups always return the authored English ([DR-20261113-12](dr-20261113-12)). A jump loop is bounded, so a script can never hang a
refresh.

## Related

- [Dialogue management](dialogue-management)
- [Dialogue content](dialogue-content-and-yarn)
- [AI architecture](ai-architecture)
- [Diplomacy (game)](diplomacy)
