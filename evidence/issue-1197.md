# Evidence — issue #1197

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1197
- PR: https://github.com/waigore/empires-of-the-sea/pull/1205 (branch `feat/1196-production-columns`, shared with #1196)
- Platform(s) exercised: suite (`tests/test_mobile_layout.gd`, point-sized
  SubViewports at 1280×720 and 914×411, real pointer events through the
  viewport)

## Expected

From the issue: HAVE and SET sit above the figures they name on every
Manufactured recipe row, and pressing − or + changes the set runs while the
ledger stays open on the PRODUCTION tab.

## Proof

### The captions

The Manufactured heading now reserves the two stepper widths
(`MANUFACTURE_COLUMNS` = HAVE 46, SET 36, then a 58 px gap for each button), and
the workshop/gate note moved **under** the recipe's name, so the words take the
column's slack and every figure is pinned to the column's right edge. The note's
width and the two buttons can no longer shift the figures away from their
captions.

`test_the_manufactured_captions_sit_above_their_figures` compares
`get_global_rect().position.x` of the HAVE and SET captions with the `have` and
`stepper` labels of **every** recipe row, at 1280×720 and at 914×411 — all equal
within 0.5 px.

### The press

`test_a_stepper_press_keeps_the_ledger_open_on_production` presses a real
`+` and a real `−` (mouse press/release pushed through the SubViewport that draws
the sheet, the path Godot uses for a mouse and an emulated touch), at both sizes:

| reading | result |
|---|---|
| runs after `+` | 1 |
| `HudPanels.is_economy_open()` after `+` | true |
| tab after `+` | `PRODUCTION` (index 0) |
| runs after `−` | 0 |
| `HudPanels.is_economy_open()` after `−` | true |

### The report

The reporter's "closes the panel immediately" half did **not** reproduce on this
branch or on `main`: the same real-event drive was run with the page scrolled to
the Manufactured rows, with a frame between press and release, on a phone-sized
viewport with touch events, and the sheet stayed open on every pass. What the
drive does catch is any future repaint that dismisses the sheet or loses the tab,
so the behaviour is pinned rather than assumed.

## Not done

No screenshot: the drives run headless. The readings are the panel's own
rects and the session's own state, not a rendered image.
