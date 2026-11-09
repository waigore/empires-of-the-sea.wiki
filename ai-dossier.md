# AI Dossier

> **Seed AI specs for Empires of the Sea.**
> Adapted from Colonize This v3 `SPEC/ai`. Mechanics and intent are preserved; CT package paths, issue numbers, and UI/program links are demoted or omitted.
>
> See [[Home]] for the index.

## Design intent

The **dossier** is the human player’s intelligence view of another nation. It must be built from **observable, PlayerView-safe** data only—never the subject’s true hidden agenda.

Logical sections:

1. **Basic intel** — Visible archetype/personality flavour, relation to observer, relative military/economic strength.
2. **Hidden agenda analysis** — Per-agenda **suspicion** scores with bands: Unknown → Possible → Likely → Almost certain → Confirmed; plus a best-guess label and confidence %.
3. **Evidence list** — Capped, chronological, human-readable summaries of observable acts (e.g. “Declared war on weaker neighbor, Turn 34”).
4. **Behavioral notes** — War history, alliance patterns, visible buildup themes.
5. **Timeline** — Chronological notable actions.

“Confirmed” means suspicion crossed a threshold—it does **not** reveal the true agenda id.

## Architecture / implementation

- Update basic intel when relation/strength changes (at least when the dossier is viewed each turn).
- Update agenda analysis when evidence is added; notes/timeline when observable events fire.
- Evidence is stored per `(observer, subject)` and capped (CT seed default **50** oldest-dropped); compute-on-demand is allowed later if observables match.
- Confidence % from suspicion bands (CT seed): 0–2 → 0%; 3–5 → 25%; 6–8 → 60%; 9–10 → 85%; 11+ → 100%.
- No internal AI intent fields in evidence text.

## Playable slice

The court panel carries a dossier under the chronicle ([DR-20261110-05](dr-20261110-05)): a best-guess line with band and confidence, a row per agenda that has reached Possible, the three newest observations, and behaviour counts (provinces, wars, alliances, calls refused). Evidence is read on demand from the court chronicle, so a save carries no extra field; only the subject's own acts count, the newest 50 are kept, and names are masked against the viewer's contacts. The true agenda is never read: `Confirmed` still does not name it. Deferred: spy and espionage evidence, build/objective notes, and a full dossier screen with a per-agenda timeline.

## Related

- [Hidden agendas](hidden-agendas)
- [Diplomacy (game)](diplomacy)
