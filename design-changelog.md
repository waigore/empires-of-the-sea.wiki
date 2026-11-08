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

## DR-20261108-01 — AI diplomacy planner selection and human-court hand-off
- **Change:** one diplomatic order per AI court per turn; `Declare War` needs a legal pair off cooldown, relation at or below the agenda ceiling (default 50) and war desire ≥ 51; low war desire prefers peace; the human always keeps consent decisions.
- **Impact:** [diplomacy](diplomacy) § GP AI policy; `scripts/ai/**`, `scripts/map/map_play_diplomacy.gd`, `docs/ai.md`.
- **Record:** [DR-20261108-01](dr-20261108-01)
