# AI Architecture

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Empires of the Sea AI (seed) is a **hybrid, deterministic** stack: characterful leaders using **only observable state**. Difficulty changes starting resources/modifiers, not the decision algorithm.

Design principles:

- Deterministic given seeds + state (replay-safe).
- Personality + hidden agenda bias goals and scores; they do not bypass legality.
- Separated concerns: **strategic goals** → **domain planners** → **orders**.

## Architecture / implementation

**Hybrid stack (conceptual):**

1. **Behavior / goals** — choose a strategic posture for the turn (expand, consolidate, trade, war prep, …).
2. **Utility domain planners** — economy, military/naval, diplomacy, research, civilians each score candidates.
3. **Order emission** — legal, budgeted orders enter the shared order pipeline.

**Per-AI turn pipeline (seed):** build AI view/config → select goals → run planners (often phase-gated) → merge/suppress orders → emit dialogue/mood as needed.

**Seeding:** global game seed → per-AI `aiSeed` → derived seeds (agenda, dialogue, tactical RNG). Same seeds ⇒ same choices.

**Notable strategic policies (seed):** victory-aware military pressure; colonial expansion paths; observer/full-AI goal phases for long campaigns. Details of phase gating and colonial pressure live in [phase planner architecture](phase-planner-architecture) and [dispatch](phase-planner-dispatch).

Research planner picks tech slots using personality research weights and economy/military needs.

## Related

- [AI personalities](ai-personalities)
- [Hidden agendas](hidden-agendas)
- [Phase planner architecture](phase-planner-architecture)
- [Phase planner dispatch](phase-planner-dispatch)
- [Economy planner](economy-planner)
