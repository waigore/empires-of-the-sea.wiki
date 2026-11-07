# Growth Stage Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Shapes early/mid AI development as a **priority vector**: worker growth, infrastructure, resource production, then military—so new empires boom before they bloated-armies.

## Architecture / implementation

**Priority vector** soft-orders investments; recipe scoring uses dampen-and-bias so ignored categories still trickle.

**Civilian routing:** feedstock tiles and fabric needs get builders first; builder relocation + move reservation prevent oscillation.

**Recruitment modulation / build suppression:** throttle military builds until economic floors are met; military fabric reservation holds inputs for upcoming recruits (AC-style guarantees in the CT seed).

**Coexistence flag:** allows parallel civilian and military pressure without one zeroing the other when weights say so.

Constants (thresholds, bias strengths) should be profile-tunable via the parameter registry when wired.

## Related

- [Economy planner](economy-planner)
- [Civilian work planner](civilian-work-planner)
- [AI architecture](ai-architecture)
