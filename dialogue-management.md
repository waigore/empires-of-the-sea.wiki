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
| game_start_intro | Opening a **new** campaign, before the first turn (a load resumes straight onto the map) | Yes (UI only) |

Blocking points suspend resolution until the client collects choices and calls a **resume** API. Flavour never blocks.

**Presentation:** blocking → **modal** by default; non-blocking may be overlay or modal. Same state+phase → same dialogue point set (determinism); only player choices diverge afterward.

## Architecture / implementation

Emitted during diplomacy resolution (or client transition for intro). Payloads must be sufficient to build the corresponding decision objects (overture / intervention / alliance).

Resume contracts are part of turn-resolution control flow (CT seed: pending-intervention and overture resume entry points). Presentation mode is carried on the dialogue point for the client; UI chrome is out of this wiki’s scope.

Intro is a client-side gate: no resume API, dismiss-only, before orders/end-turn are available.

## Playable slice (Empires of the Sea code)

| Kind | Shipped | Notes |
|------|---------|-------|
| overture_target_response | Yes (rival proposal prompt) | Accept / Refuse suspend the turn |
| intervention_choice | Yes | Intervene / Stand aside / Protest |
| alliance_offer_response | Yes (rival proposal prompt) | Accept / Refuse |
| call to arms | Yes | Join / Refuse breaks the alliance |
| dialogue_flavour | Yes | The envoy strip under the court panel's herald line |
| battle result (event beat) | Yes | The court that read the verdict answers the field, the siege or the water on its own page; the line never enters the chronicle ([DR-20261111-01](dr-20261111-01)) |
| home-front event beat | Yes | A study the crown finished, a hostile host at its seat and a Tribe it colonised are answered by the court each act belongs to, on that court's page; no modal, no toast ([DR-20261111-08](dr-20261111-08)) |
| game_start_intro | Yes (the crown's charge) | A printed broadside between the capital chart and the first turn: one press (or back) begins the age, and the campaign's terms are printed on it ([DR-20261110-35](dr-20261110-35)) |

Presentation is the court panel and the proposal banner, never a separate modal
stack; the same state and phase always yield the same point set
([DR-20261110-04](dr-20261110-04)).

## Related

- [Dialogue content](dialogue-content-and-yarn)
- [Dialogue and mood](dialogue-and-mood)
- [Diplomacy (game)](diplomacy)
