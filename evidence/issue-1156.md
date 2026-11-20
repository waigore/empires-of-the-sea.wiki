# Evidence — issue #1156

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1156
- PR: [#1166](https://github.com/waigore/empires-of-the-sea/pull/1166)
- Platform(s) exercised: macOS arm64, Godot 4.7.2, desktop window at 1280×720

## Expected

- Lens colour wash edges are softened so they sit with the map's slightly curved tiles.
- Every lens that uses the shared wash gets the same treatment — not only diplomacy and crown road.
- Route marks, gap badges and legend chips stay as they are (wash only).
- `docs/requirements.md` / `docs/rubric.md` ask for soft lens washes that match map tile edges.

## Proof

Before is `main` at `1cd7d050`. After is PR #1166. Camera set by the same
harness (`tests/map_shot.gd`), same seed, same zoom.

### Diplomacy lens, fit zoom

![diplomacy lens before and after at fit zoom](issue-1156-diplomacy-fit.png)

### Crown-road lens, fit zoom

![crown-road lens before and after at fit zoom](issue-1156-crown-fit.png)

### Close zoom (4× crop of the same tiles)

![diplomacy lens edge, before and after](issue-1156-diplomacy-close.png)

![crown-road lens edge, before and after](issue-1156-crown-close.png)

### Whole frame after the fix

![diplomacy lens over the Old World](issue-1156-diplomacy-full.png)

### Logs

```text
gd-tools test --coverage ... tests/test_ai_rules.gd tests/test_map_screen.gd \
  tests/test_map_view_rules.gd tests/test_wash_bake.gd
All 1108 test(s) passed.
Patch coverage: 93% (gate 80%).
python tools/lint_docs_words.py      → All 44 docs ≤ 500 words.
python tools/lint_arch.py            → arch-lint OK (RUB-P3-01…05).
Full run: evidence/issue-1156-tests.log
```

The measured edge ramp at fit zoom is 5 screen pixels from 20% to 80% of the
wash, where `main` steps in 1 pixel. The bake costs 0.4 ms for the 163 runs of
a whole Old World reading, and a reading now draws once instead of once per run.

## Notes

- `WashBake` is the one shared helper: both wash lenses bake on `refresh()` and
  draw one texture. A future wash lens inherits the soft edge by using it.
- The wash keeps its tint and veil: the two layers are folded into one
  translucent colour, so on-screen strength and coverage are unchanged.
- Routes, gap badges, slips and legend chips are untouched — the diff only
  reaches the wash.
- `REQ-P1-03` now reads "map washes on soft tile edges"; `RUB-P1-03` names the
  same bar. Both docs stay at the 500-word limit.
- Wiki Game rules untouched: this is presentation (P1), not a rules outcome.
