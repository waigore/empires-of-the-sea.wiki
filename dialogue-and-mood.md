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

**Seeding / cadence:** dialogue seed from the AI seed hierarchy. Optional agenda comments about once every **7** turns when `dialogueSeed % 7 == 0`.

**Reactive gate example:** `attack_on_ally` requires a **formal alliance** treaty—not merely a high informal relation band.

## Related

- [Dialogue management](dialogue-management)
- [Dialogue content](dialogue-content-and-yarn)
- [AI architecture](ai-architecture)
- [Diplomacy (game)](diplomacy)
