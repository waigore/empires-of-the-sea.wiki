# AI Personalities

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Each Great Power has a **fixed leader personality** for the whole game. Personality biases **goal selection** (what the AI tries to do) and **utility scoring** (which candidate orders win).

Canonical leaders / archetypes:

| Leader | Archetype | War | Emphasis |
|--------|-----------|-----|----------|
| Victoria | industrial_trader | Low | Ships, industry, trade, alliances |
| Napoleon | fortifier | High | Forts, army, military research |
| Isabella | explorer | Medium | Explorers, ships, gold provinces |
| Henry | navigator | Very low | Ships, trade, exploration |
| De Ruyter | merchant | Low | Trade ships, subsidies, economy |
| Frederick | defender | Medium | Forts, elite army |
| Gustavus | tactician | Medium | Combined arms, artillery, navy |

Domain weight vectors (economy / military / diplomacy / research) differ by archetype. Behavioral thresholds also shift: war likelihood, peace tendency, alliance tendency, research category preference. Effects **combine with** [hidden agendas](hidden-agendas): the leader's weights order research and set its funding step, and the agenda's own traits (peace bar, treaty and trade prices, the grudge it keeps, its catch-up step) ride on top ([hidden-agendas](hidden-agendas) § Scoring hooks, [DR-20261111-27](dr-20261111-27)). Personality weights **do not** replace player-facing [leader bonuses](leader-bonuses) ([DR-20261113-18](dr-20261113-18)) — bonuses are rules effects; personalities only bias AI planning.

**Difficulty does not change personality or AI algorithm**—only starting resources and ruleset modifiers. No planner, score or tie-break reads the level; in battle every rival shares one factor and the human has none, so a rival-versus-rival ratio never moves ([DR-20261111-23](dr-20261111-23)).

## Architecture / implementation

Personality is read-only config supplied into the AI order-generation path as part of an AI config object.

- Resolve display/combat `leaderKey` → **canonical leader id** (victoria, napoleon, …) for lookups.
- Active key: `personalityId` if it names a known archetype; else canonical `leaderId`; else neutral defaults.
- Domain weights, goal weights, and thresholds come from that lookup; exact numbers live in data config, not in this page.
- **Civilian weights** (`staff`): the archetype's relative preference per civilian type, the one crew it keeps beyond the region's work — a type weighted 3 is the court's own crew, missing reads the published hire order. The civilian build planner reads it ([civilian-build-planner](civilian-build-planner), [DR-20261117-04](dr-20261117-04)).

CT seed note: personality tables historically lived in game-data AI personality config; ruleset JSON overlays were deferred.

**Money outranks the archetype (current product):** a personality biases which orders a
court prefers, never whether it can afford them. A court that cannot pay for the muster it
is saving for reads the money goal before any weight vector and stops spending — studies,
imports, hires and new wars — whatever its archetype or hidden agenda (DR-20261113-19).

## Related

- [AI architecture](ai-architecture)
- [Hidden agendas](hidden-agendas)
- [Leader bonuses (game)](leader-bonuses)
- [Diplomacy planner](diplomacy-planner)
