# Dialogue Content and Yarn

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

Dialogue **lines and choices** are authored content, separate from AI logic. Each dialogue point maps to a **content key** → named script node (Yarn/Jenny style) with lines, variables, and options that bind to **game outcomes**.

Typical kinds → outcomes:

| Kind | Player options | Outcome |
|------|----------------|---------|
| overture_target_response | Accept / Reject | Overture decision |
| intervention_choice | Intervene / Do nothing / Protest | Intervention choice |
| alliance_offer_response | Accept / Refuse | Alliance decision |
| dialogue_flavour | Dismiss | None |
| game_start_intro | Begin | None (UI gate only) |

Variables (names, stage, province, era) personalize text. No asset paths in the dialogue model—keys and variables only.

## Architecture / implementation

**Node naming (seed convention):** `DialoguePoint/<kind>/<situation>` (e.g. `DialoguePoint/overture_target_response/embassy`). Intervention uses a small fixed node set (intro / situation / reaction_*).

**Runtime:** Game layer sets Yarn variables, jumps to the node, maps option commands/tags (`Accept`, `Reject`, `Intervene`, …) to resume payloads.

**Game start intro:** archaic “age of imperialism” challenge; single dismiss option before play.

Content keys must be stable so authored scripts stay aligned. **English is the only supported language** ([DR-20261113-12](dr-20261113-12)). Province variables use prefixed ids ([world-model identity](world-model-identity)).

## Playable slice (Empires of the Sea code)

| Area | Shipped | Notes |
|------|---------|-------|
| Content keys | `DialoguePoint/<category>/<situation>` | Stable; 45 points across diplomatic / negotiation / reactive / agenda / event ([DR-20261110-04](dr-20261110-04), [DR-20261111-01](dr-20261111-01), [DR-20261111-08](dr-20261111-08)) |
| Authorship | GDScript catalogue, plus a Yarn runtime for the standing word | `YarnScript` parses `title:`/`tags:`/`---`/`===` nodes, `YarnExpr` reads conditions and `YarnRunner` runs a node beat by beat; the five `reactive/standing_*` points are authored as Yarn nodes titled with their content key, and `DialogueCatalog` merges both tables ([DR-20261113-01](dr-20261113-01)) |
| Variables | `{speaker}`, `{other}`, `{$variable}` | Names arrive already masked; a Yarn line may also fill a `$variable` the game set. No asset paths, no ids |
| Options | Accept / Reject / Intervene / Protest / Stand aside / Join / Refuse | Bound to the shipped consent prompts, not Yarn commands; a `->` option and its `<<command>>` are read by the runtime and await an authored scene ([DR-20261113-01](dr-20261113-01)). The prompts' own words — caption, stakes, terms, the envoy's face, every answer — are one keyed catalogue, `ConsentCopy` (`Prompt/<subject>/<line>`), shared by the court banner and the map despatch ([DR-20261113-10](dr-20261113-10)) |
| Localization | **English only** | Stable keys remain (`DialoguePoint/<point>/<variant>`, `Prompt/…`); `DialogueLocale` always returns the authored English. Shipped `.po` files, OS-tongue follow, and the tongue picker are removed ([DR-20261113-12](dr-20261113-12); supersedes [DR-20261113-06](dr-20261113-06)–[11](dr-20261113-11)) |
| Prompt words | `ConsentCopy.catalogue()` — 36 lines | `Prompt/declaration`, `Prompt/call/*`, `Prompt/intervention/*`, `Prompt/proposal/*`, `Prompt/button/*`, `Prompt/mood/*`; English catalogue shared by the court banner and the map despatch; no rule reads the words ([DR-20261113-10](dr-20261113-10), [DR-20261113-12](dr-20261113-12)) |
| Intro | Yes (the crown's charge) | `intro/opening` in `CampaignIntro` — the one point the reader's own court speaks, so it stays out of the court-to-court catalogue ([DR-20261110-35](dr-20261110-35)) |

## Related

- [Dialogue management](dialogue-management)
- [Dialogue and mood](dialogue-and-mood)
