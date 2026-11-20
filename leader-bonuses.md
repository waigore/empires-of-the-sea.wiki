# Leader Bonuses

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

**Current product ([DR-20261113-18](dr-20261113-18)).** Each Great Power fields
one leader with **one primary bonus** keyed by historical flavour. Land melee is
no longer the only domain: charting, Tribe first contact, naval strength, and
research funding may apply when the table says so. The combat-only seed
(Napoleon / Frederick melee only; no naval or economy) is superseded.

---

## Leader Selection

- Each **Great Power** has one **leader** for the game, chosen at **game start** (capital-choice or setup phase).
- **Human players:** Select leader via UI (or accept default). **AI GPs:** Leader assigned from config (e.g. default variant per GP).
- Leader is stored as **leaderKey** on the Player; serialized with the game. No mid-game change.
- Default fielded keys ([naming](naming) § Naming Model; `LeaderCatalog`): `isabella` (Spain), `victoria` (England), `napoleon` (France), `henry` (Portugal), `de_ruyter` (United Provinces), `gustavus` (Sweden). `frederick` remains in the bonus table for substring / future variants; it is not a default crown today.

---

## Design notes

Normative balance for authors and implementers ([DR-20261113-18](dr-20261113-18)):

1. **One primary bonus** per `leaderKey` — never stack a second domain on the same key.
2. **Napoleon is the land apex** (+25%); no other leader publishes a land % at that tier.
3. **Gustavus vs Frederick:** attack-only vs defence-only land % so two captains do not read as twins.
4. **Naval exception:** only keys that publish a naval row (`de_ruyter`) modify naval strength; other keys do not.
5. **Isabella vs Henry:** Spain = Tribe diplomacy lean; Portugal = sea charting lean — no double fog.
6. **Victoria:** funding RP efficiency only — no free techs, no extra research slots.
7. **AI personalities** ([ai-personalities](ai-personalities)) are planner weights; they do not replace or double these bonuses.
8. Magnitudes stay in the **~10–25%**, **+1 ring**, or **+10 relation** band so a leader is noticeable but not a solo win condition.

---

## Bonus Table

Leaders are identified by **leaderKey** (string). Each key maps to **exactly one** primary effect:

| leaderKey | Display (default crown) | Effect |
|-----------|-------------------------|--------|
| `napoleon` | Napoleon (France) | **+25% land combat strength** (attacker and defender) |
| `gustavus` | Gustavus Adolphus (Sweden) | **+15% land combat strength when attacking** |
| `frederick` | Frederick *(table / future variant)* | **+15% land combat strength when defending** |
| `isabella` | Isabella I (Spain) | **GP–Tribe first contact** opens at relation **60.0** (not 50.0) |
| `henry` | Henry the Navigator (Portugal) | On ship reveal of a sea zone, the coastal land ring grows by **one further orthogonal step**, those tiles `fullyVisible` |
| `de_ruyter` | Michiel de Ruyter (United Provinces) | **+15% naval combat strength** |
| `victoria` | Victoria (England) | Research funding RP × **1.15** (applied to base funding RP, before spy boost) |
| `reserve` / unknown | Reserve | No bonus |

**Land strength** multipliers apply in land auto-resolve and Quick Battle via the side multiplier ([combat](combat), `ArmyModifiers`): e.g. Napoleon `1.25`, Gustavus attack `1.15`, Frederick defence `1.15`. A side that is not attacking (Gustavus) or not defending (Frederick) uses `1.0` from that leader.

**Naval strength** (`de_ruyter` only): multiply that side's published naval strength by `1.15` before the engagement compare ([ships-and-naval](ships-and-naval)). Other leaders contribute `1.0`.

**Isabella:** when [diplomacy](diplomacy) § GP–Tribe first contact persists `AT_PEACE` for this crown, set score **60.0** (Neutral standing unchanged unless another rule says otherwise). Later decay and events use the normal rules from that score.

**Henry:** after the published ship coastal ring is applied ([fog-and-exploration](fog-and-exploration)), promote one further orthogonal land ring from those newly revealed coastal tiles to `fullyVisible` for that player. Water tiles and inland tiles beyond that extra ring are unchanged by this bonus.

**Victoria:** `researchRP = fundingBaseRP × 1.15`, then apply spy boosts on that product as today ([research-state](research-state)).

**LeaderKey format and matching:** Exact key in the table first; if no exact match, case-insensitive substring for known keys (e.g. `france_napoleon_leader` → `napoleon`). Unknown keys receive no bonus.

**Where defined:** This table is the design source of truth. Implementation maps the rows in rules code (`LeaderCatalog` and domain resolvers); a ruleset-driven loader remains deferred ([ruleset-config](ruleset-config)).

---

## When Bonuses Apply

| Domain | Who | When |
|--------|-----|------|
| Land combat | `napoleon`, `gustavus` (attack), `frederick` (defence) | Land auto-resolve and Quick Battle; defender uses province owner's GP leader; each attacker side uses that side's GP leader |
| Naval combat | `de_ruyter` only | Contested sea-zone resolution; same owner lookup per side |
| Tribe first contact | `isabella` | When this crown's GP–Tribe relation is first persisted |
| Ship fog reveal | `henry` | When this crown's squadron reveals a sea zone (Movement / fog resolution) |
| Research | `victoria` | Research phase RP from funding |

Leaders **without** a row in a domain do not modify that domain. Medals, terrain, feeding, difficulty, and tech modifiers still apply beside leader effects where those systems already do.

---

## Application Rule (land)

- **Defender:** Province owner's GP player leader → land bonus if that key publishes defender (or both-sides) land strength.
- **Attacker:** Each attacking side's GP player leader → land bonus if that key publishes attacker (or both-sides) land strength.
- Province owner lookup uses prefixed province ids and region-scoped lookup; see [world-model-identity](world-model-identity).

---

## Acceptance criteria

- **Leader selection:** Each Great Power has exactly one leader for the game, chosen at game start (human via UI or default; AI from config). Leader is stored as leaderKey on the Player and serialized; no mid-game change.
- **One primary bonus:** Each known key implements exactly the effect in § Bonus Table; `reserve` / unknown → none.
- **Land:** Napoleon +25% both sides; Gustavus +15% attack only; Frederick +15% defence only; applied as multipliers before resolution in land auto-resolve and Quick Battle.
- **Naval:** Only `de_ruyter` applies +15% naval strength; other keys do not alter naval combat via leader.
- **Isabella:** First GP–Tribe contact for that crown opens at relation 60.0.
- **Henry:** Ship coastal reveal includes one extra orthogonal land ring at `fullyVisible`.
- **Victoria:** Funding RP × 1.15 before spy boost.
- **UI:** Setup and any bonus label copy name the published effect (not a generic “no land-combat bonus” for keys that have non-land effects). **In play ([DR-20261120-09](dr-20261120-09)):** the pause page prints the crown's own line — `Napoleon — +25% land-combat strength`, the same wording the new-game chooser uses (`LeaderCatalog.crown_line`) — and every court dossier names, under the leader, the effect that court's key brings (`+15% naval-combat strength`); a crown that fields no leader prints no effect, and neither surface names a bonus the table does not publish.
- **Matching:** Exact key first, then case-insensitive substring; unknown → no bonus.
