# Design Changelog

Newest-first log of design clarifications. Each line references a [Design Record](design-records) ID.

Format per entry:

```text
## DR-YYYYMMDD-NN — Short title
- **Change:** one sentence
- **Impact:** wiki pages + systems touched
- **Record:** [DR-YYYYMMDD-NN](dr-YYYYMMDD-NN)
```

---

## DR-20261108-03 — Decided campaigns and refused loads
- **Change:** A save made after military victory reloads decided (overlay mounted, turns shut); unreadable or newer-format loads are refused with a visible notice and never replace the current campaign.
- **Impact:** [campaign-persistence](campaign-persistence) § Load and resume; [victory](victory); `scripts/save/**`, `scripts/rules/victory_state.gd`, `scripts/map/map_play_setup.gd`.
- **Record:** [DR-20261108-03](dr-20261108-03)

## DR-20261108-02 — Campaign persistence: snapshot contract
- **Change:** One local slot per campaign (5 slots) holds every state a court reads this turn — including AI agendas/cooldowns, leaders, feeding and victory — with documented defaults for legacy fields; saving is player-initiated only (no autosave).
- **Impact:** new [campaign-persistence](campaign-persistence) Game rules page; `scripts/save/**`, `scripts/ai/ai_state.gd`.
- **Record:** [DR-20261108-02](dr-20261108-02)

## DR-20261108-01 — AI diplomacy planner selection and human-court hand-off
- **Change:** one diplomatic order per AI court per turn; `Declare War` needs a legal pair off cooldown, relation at or below the agenda ceiling (default 50) and war desire ≥ 51; low war desire prefers peace; the human always keeps consent decisions.
- **Impact:** [diplomacy](diplomacy) § GP AI policy; `scripts/ai/**`, `scripts/map/map_play_diplomacy.gd`, `docs/ai.md`.
- **Record:** [DR-20261108-01](dr-20261108-01)
