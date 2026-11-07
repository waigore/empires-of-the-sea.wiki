# Dialogue Management

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

One model covers **when** AI–human dialogue appears, whether it **blocks** the turn, and **how** it is presented.

| Kind | When | Blocking |
|------|------|----------|
| overture_target_response | Diplomacy phase; human is overture target | Yes |
| intervention_choice | After GP war on Minor/Tribe; human has embassy or purchased land there | Yes |
| alliance_offer_response | Alliance proposal targets human | Yes |
| dialogue_flavour | Commentary / reaction events | No |
| game_start_intro | Entering in-game after new/load | Yes (UI only) |

Blocking points suspend resolution until the client collects choices and calls a **resume** API. Flavour never blocks.

**Presentation:** blocking → **modal** by default; non-blocking may be overlay or modal. Same state+phase → same dialogue point set (determinism); only player choices diverge afterward.

## Architecture / implementation

Emitted during diplomacy resolution (or client transition for intro). Payloads must be sufficient to build the corresponding decision objects (overture / intervention / alliance).

Resume contracts are part of turn-resolution control flow (CT seed: pending-intervention and overture resume entry points). Presentation mode is carried on the dialogue point for the client; UI chrome is out of this wiki’s scope.

Intro is a client-side gate: no resume API, dismiss-only, before orders/end-turn are available.

## Related

- [Dialogue content](dialogue-content-and-yarn)
- [Dialogue and mood](dialogue-and-mood)
- [Diplomacy (game)](diplomacy)
