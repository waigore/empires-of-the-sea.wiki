# AI Profile Overrides

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

External profiles must be able to **replace** hardcoded AI constants on the live full-AI path so observers, experiments, and difficulty flavours can change behavior without code edits.

At game creation, an AI slot may bind a blessed profile name; that binding is fixed for the run.

## Architecture / implementation

**Carrier:** profile id (or inline parameter map) attached to the AI config for that Great Power.

**Resolution:** for each registry key, use profile value if present and in bounds; else default. Planners read only through this resolution helper—no silent bypass.

**Trace:** turn traces should record which profile id was active to explain divergent behavior ([turn trace interpretation](turn-trace-interpretation)).

Scope (seed): personality-parameter categories first; victory-config-style overrides remain separate unless explicitly added.

## Related

- [AI parameter registry](ai-parameter-registry)
- [AI architecture](ai-architecture)
- [Turn trace interpretation](turn-trace-interpretation)
