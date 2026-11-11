# Leader Bonuses

> **Seed design rules for Empires of the Sea.**
> Mechanics are carried over from the Colonize This v3 game-rules specs as a starting point.
> Framing and cross-links are adapted for this wiki. CT package names, issue numbers, and implementation notes are historical seed context—revise as Empires of the Sea diverges.
>
> See [[Home]] for the full index.

---

## Leader Selection

- Each **Great Power** has one **leader** for the game, chosen at **game start** (capital-choice or setup phase).
- **Human players:** Select leader via UI (or accept default). **AI GPs:** Leader assigned from config (e.g. default variant per GP).
- Leader is stored as **leaderKey** on the Player; serialized with the game. No mid-game change.

---

## When Bonuses Apply

Leader bonuses apply to **land combat only** (not naval):

- **Auto-resolve combat** (main game turn resolution): when resolving a land BattleContext, the combat resolver reads the defender’s and each attacker’s GP, looks up each player’s leaderKey, and applies the corresponding bonus to that side’s strength (or modifiers) before resolving the engagement.
- **Quick Battle** (dev tools or in-game quick battle): same rule; both sides get their GP’s leader bonus.

Naval combat is resolved per [ships-and-naval](ships-and-naval) and naval-combat-resolution _(CT program spec; out of wiki scope)_; leader bonuses are **not** applied there (medal and tech modifiers only).

Bonuses are **combat-only** (no economy or research bonus from leader).

---

## Bonus Table

Leaders are identified by **leaderKey** (string). Each key maps to a **combat
modifier**. Every Great Power the product fields has one, so no crown sails
under a captain with no land bonus ([DR-20261111-24](dr-20261111-24)):

| leaderKey | Crown | Effect |
|---|---|---|
| `napoleon` | France | +25% land strength (attacker and defender side) |
| `gustavus` | Sweden | +20% land strength |
| `isabella` | Spain | +15% land strength |
| `victoria` | England | +10% land strength |
| `de_ruyter` | United Provinces | +10% land strength |
| `henry` | Portugal | +5% land strength |
| `reserve` / default | Minors, Tribes, no leader | No bonus (0%) |
| `frederick` | seed key; no shipped crown fields it | +15% land strength |

The order follows the captain's field reputation and the roster's war appetite
(high → very low, see [ai-personalities](ai-personalities) § Canonical leaders),
so the strongest land captain carries the strongest multiplier. A captain whose
reputation is naval (Henry the Navigator, De Ruyter) still carries a small land
bonus: leader bonuses are land-only, so a naval hero is not given a sea bonus
here.

Modifiers are applied as multipliers to the side’s effective strength (e.g. 1.25
for +25% melee) before the combat formula. If a leaderKey is unknown, treat as no
bonus.

**LeaderKey format and matching:** The value stored on the Player may be an exact key (`napoleon`, `gustavus`, `reserve`) or a variant id (e.g. `france_napoleon_leader`, `sweden_gustavus_leader`). Lookup is: (1) exact key in the table first; (2) if no exact match, case-insensitive substring: key containing `napoleon` → +25%, containing `gustavus` → +20%, and so on down the table. Any other or unknown key receives no bonus (multiplier 1.0).

**Where defined (current product):** The leaderKey → melee multiplier table above is the **source of truth** for design defaults. In the current (current product) implementation, the program does **not** read this table from the ruleset. The mapping is implemented as **code constants** in `scripts/rules/leader_catalog.gd` (`LeaderCatalog.MULTIPLIERS`), which setup, the save codec and combat modifiers all read. Ruleset-driven override for the leader bonus table is **deferred**. When added, the key path and loader contract will be specified in this document and in [ruleset-config](ruleset-config); program loading: ruleset-config _(CT program spec; out of wiki scope)_.

---

## Application Rule

- **Defender:** Use defender faction’s GP player (province owner); apply that player’s leader bonus to defender strength. Province owner lookup uses prefixed province ids and region-scoped lookup; see [world-model-identity](world-model-identity).
- **Attacker:** For each attacking side, use that side’s GP player; apply that player’s leader bonus to that attacker’s strength.
- Bonuses are symmetric (same multiplier type for attacker and defender); only the owning player's leader matters for each side.

---

## Acceptance criteria

- **Leader selection:** Each Great Power has exactly one leader for the game, chosen at game start (human via UI or default; AI from config). Leader is stored as leaderKey on the Player and serialized; no mid-game change.
- **Combat-only (land):** Leader bonuses apply only in land auto-resolve combat and Quick Battle; they do not apply to naval combat. No economy or research effect.
- **Bonus table:** The leaderKey → modifier mapping is the source of truth, and every Great Power the product fields has a row (`napoleon` +25%, `gustavus` +20%, `isabella` +15%, `victoria` +10%, `de_ruyter` +10%, `henry` +5%; `reserve`/default 0%). Unknown leaderKey is treated as no bonus. Variant ids (e.g. `france_napoleon_leader`) are matched per § LeaderKey format and matching (exact first, then case-insensitive substring).
- **Application:** Defender uses province owner's GP leader (province lookup prefixed and region-scoped per [world-model-identity](world-model-identity)); each attacker side uses that side's GP leader. Bonuses are applied as multipliers to effective strength before resolution.
- **Implementation:** Combat resolver and quick battle apply leader bonuses per combat-resolution _(CT program spec; out of wiki scope)_ and quick-battle-resolution _(CT program spec; out of wiki scope)_.
