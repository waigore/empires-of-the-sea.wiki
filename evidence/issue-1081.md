# Evidence — issue #1081

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1081
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1083
- Platform(s) exercised: macOS desktop, real window (1280x720), live province
  dossier. The drag is one shared path for mouse and emulated touch, and no
  platform-specific code changed.

## Expected

Dragging any plate follows the pointer smoothly, with no jitter and no
fight-back, at slow or fast speeds.

## Proof

### What was wrong

`gui_input` reports `event.position` in the grab's own frame, and the grab
rides the plate. So every move changed the frame the next move was measured
in: the plate ate its own travel, lagged by about half, and stepped forward
and back on alternate events. The faster the pointer, the bigger the step
back.

### The pointer trail on a real dossier

A drive opens the province dossier on a real campaign and flick-drags it in
eight equal steps of 40 px left / 20 px down, re-reading each event's local
point against the plate as it now stands (what the engine reports).

Before (`main`, the merged base):

```text
step 1: pointer (-40.0, 20.0)  plate (-40.0, 20.0)  lag 0.0 px
step 2: pointer (-80.0, 40.0)  plate (-40.0, 20.0)  lag 44.7 px
step 3: pointer (-120.0, 60.0)  plate (-80.0, 40.0)  lag 44.7 px
step 4: pointer (-160.0, 80.0)  plate (-80.0, 40.0)  lag 89.4 px
step 5: pointer (-200.0, 100.0)  plate (-120.0, 60.0)  lag 89.4 px
step 6: pointer (-240.0, 120.0)  plate (-120.0, 60.0)  lag 134.2 px
step 7: pointer (-280.0, 140.0)  plate (-160.0, 80.0)  lag 134.2 px
step 8: pointer (-320.0, 160.0)  plate (-160.0, 80.0)  lag 178.9 px
pointer marker at (669.054, 249.0)
header top-left (824.054, 164.0), size (359.9999, 532.0)
worst lag: 178.9 px
```

Every other step does nothing and the plate falls further behind — the
reported jitter and pull-back, growing with the step size.

After (this PR):

```text
step 1: pointer (-40.0, 20.0)  plate (-40.0, 20.0)  lag 0.0 px
step 2: pointer (-80.0, 40.0)  plate (-80.0, 40.0)  lag 0.0 px
step 3: pointer (-120.0, 60.0)  plate (-120.0, 60.0)  lag 0.0 px
step 4: pointer (-160.0, 80.0)  plate (-160.0, 80.0)  lag 0.0 px
step 5: pointer (-200.0, 100.0)  plate (-200.0, 100.0)  lag 0.0 px
step 6: pointer (-240.0, 120.0)  plate (-240.0, 120.0)  lag 0.0 px
step 7: pointer (-280.0, 140.0)  plate (-280.0, 140.0)  lag 0.0 px
step 8: pointer (-320.0, 160.0)  plate (-320.0, 160.0)  lag 0.0 px
pointer marker at (688.8506, 249.0)
header top-left (683.8506, 244.0), size (360.0001, 532.0)
worst lag: 0.0 px
```

The plate is under the pointer on every step. (The docked x differs by a few
pixels between the two runs — the dossier opens against the dock's side; the
travel is what the case measures.)

### The pointer, before and after

The pale-gold square below is where the pointer really is at the end of the
flick. Before, the plate is left behind it; after, the pointer sits on the
plate's header.

![Before: the plate trails the pointer](images/issue-1081-before.png)

![Before, zoomed: the pointer is well left of the plate's edge](images/issue-1081-before-crop.png)

![After: the plate is under the pointer](images/issue-1081-after.png)

![After, zoomed: the pointer sits on the plate's header](images/issue-1081-after-crop.png)

### Suites

- `tests/test_ai_rules.gd`, `tests/test_mobile_layout.gd`,
  `tests/test_panel_parts_rules.gd` — **1104 passed**.
- Patch coverage gate: **100%** of changed lines (80% required).
- `arch-lint` OK; `e2e-smoke` and `build` green on the PR.
- New regression case: a fast pointer walk in equal steps keeps the plate
  under the pointer. It fails on `main` at step 2 and passes on this PR.

## Notes

The fix reads the pointer through the grab's canvas transform on both press
and motion, so the delta is the pointer's travel in one fixed frame. The
clamp still keeps `MIN_VISIBLE` on screen, so a plate that reaches the edge
stops there and returns with the pointer — that is the clamp, not
fight-back.