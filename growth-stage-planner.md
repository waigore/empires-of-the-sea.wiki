# Growth Stage Planner

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Shapes early/mid AI development as a **priority vector**: income, then worker growth,
infrastructure and resource production, then military — so new empires boom before they
bloated-armies. Money is the first rung and not merely one of the others while a court
fights: it reads its money goal before its planners run, and a court at war that cannot pay
for its next regiment keeps its coin back (DR-20261113-19, narrowed by DR-20261113-22,
[ai-architecture](ai-architecture) § Money first). At peace the court still spends on the
economy — studies, inputs and the civilians whose works and deeds are its income — because
holding a war chest a peaceful court does not need cost the proxy 23 provinces
(DR-20261113-22).

## Architecture / implementation

**Priority vector** soft-orders investments; recipe scoring uses dampen-and-bias so ignored categories still trickle.

**Civilian routing:** feedstock tiles and fabric needs get builders first; builder relocation + move reservation prevent oscillation.

**Recruitment modulation / build suppression:** throttle military builds until economic floors are met; military fabric reservation holds inputs for upcoming recruits (AC-style guarantees in the CT seed).

**Coexistence flag:** allows parallel civilian and military pressure without one zeroing the other when weights say so.

Constants (thresholds, bias strengths) should be profile-tunable via the parameter registry when wired.

### Playable slice (Empires of the Sea)

The muster is throttled by the growth stage (`AiArmyReinforce`): a court raises one
line regiment a turn only while it sits under `army.regiment_target` (8), plus
`army.war_extra` (4) at war, and only if it still holds `army.min_treasury`
(1,000 ducats) and `army.min_peasants` (3) peasants after paying — so a poor court
builds its economy first ([ai-architecture](ai-architecture) § Land reinforcement,
[DR-20261111-04](dr-20261111-04)).

The **fabric reservation** is now live beside it
([DR-20261113-08](dr-20261113-08)). A court that is under its target and could pay
a muster names the pattern it *would* raise — the strongest line its treasury,
labour pool and techs open, materials aside (`AiArmyReinforce.next_type`) — and
keeps that pattern's whole input row out of the market: the trade pass reserves it
with the production inputs and the rations (`MapPlayEconomyAi._reserved_inputs`),
and bids for a shortfall in it ahead of every other build input
(`AiMarketPlanner`). A court at its target, at a labour floor, or under the war
chest reserves nothing and trades as before. Nothing on the muster path changes:
the muster itself still needs the materials in hand, so the provision is what lets
a court that sold its cloth raise its next regiment at all.

## Related

- [Economy planner](economy-planner)
- [Civilian work planner](civilian-work-planner)
- [AI architecture](ai-architecture)
