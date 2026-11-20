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

## Playable slice

The binding is live ([DR-20261120-08](dr-20261120-08)): the new-game screen's
**RIVAL TEMPERAMENTS** block offers the three blessed profiles for every rival,
prints one line under a non-neutral row naming what it shifts, and names the
picks in the ready summary. `AiProfile` is the one home — `roster` publishes
faction → id for every Great Power, `from_saved` rehydrates a save (an unnamed
or unblessed crown plans **normal**), and `for_court(faction, seed, profiles)` is
the one config path the AI turn, the peace answer, the victory press, the navy
chest, the objective ledger and the observatory all build through. The run
keeps its pick — `GameConfig.ai_profiles` carries the setup's choice, the
router stamps it onto `AiState.profiles`, and the save already carries that
bookkeeping — and the turn trace's `profile` field names the id each court
read. A run that binds nothing resolves exactly on the registry defaults.

## Related

- [AI parameter registry](ai-parameter-registry)
- [AI architecture](ai-architecture)
- [Turn trace interpretation](turn-trace-interpretation)
