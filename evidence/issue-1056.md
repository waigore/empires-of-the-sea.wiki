# Evidence — issue #1056

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1056
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1062
- Platform(s) exercised: Linux desktop (headless rules + real HUD drives); the
  lane's code is shared with the phone layout and no geometry changed

## Expected

- End Turn still shows the turn herald; the market suffix is unchanged.
- Player-action toasts still fire.
- Automatic non-danger toasts no longer fire; the same news stays reachable on
  the Gazette and/or an existing non-toast channel.
- The danger set still toasts.
- Playable on desktop and mobile.
- Wiki: a **HUD toasts** page with the full inventory, linked from Home and the
  Gazette, with the Gazette's "Not the Gazette" section updated.

## Proof

### The lane on a real campaign

A drive opens a real campaign (seed 1500, advanced start, Spain), seats three
spies on rival provinces, and ends three turns, refusing every consent prompt.
Every line the despatch lane raised is printed:

```text
--- End Turn 100 (now 101) ---
  lane: Spain stands aside; its embassy with Austria is lost.
  lane: Spain stands aside; its deeds in Austria stay in its hands.
  lane: Turn 101 — 1700. The market cleared: 45 ducats in shares.
  gazette sheets filed: 1
--- End Turn 101 (now 102) ---
  lane: United Provinces's squadron in the Mar de Cerdeña is read — 25.9 strength.
  lane: Turn 102 — 1701. The market cleared: 36 ducats in shares.
  gazette sheets filed: 2
--- End Turn 102 (now 103) ---
  lane: Spain stands aside; its embassy with Scotland is lost.
  lane: England's fleet is sighted in the Mar Egeo
  lane: Turn 103 — 1702. The market cleared: 36 ducats in shares.
  gazette sheets filed: 3
```

(The three `The Indies await` lines the drive printed first were the chart's
boot briefing, raised before the first End Turn.)

Three full turns and three spies abroad raise the herald, the crown's own
consent answers, one closed watch and one sighting — the danger/intel set. No
spy despatch, no rearm, no wall, no Build/Work line and no rival battle takes
the lane.

### The quiet news still reads

![The Gazette's sheet after the same turns](images/issue-1056-gazette.png)

At the close of the same turn the Gazette narrates the rival war and peace, the
crown's own stand-aside, the protests, the two rival battles (Guimarães and the
Mar Egeo) and the state of the age — the news the lane no longer repeats.

### Suites

- 16 impacted suites green on the merged tree (CI selection).
- Patch coverage gate: **87%** of changed lines (80% required).
- `e2e_smoke`: all asserts passed.
- New assertions: the end-turn lane keeps the herald and drops the rearm, wall,
  spy-despatched and harvest lines; a rival sea fight and a rival's drowned
  regiment stay off the lane; only the incoming raid toasts; the ledger's
  trouble cut keeps only what asks for action.

### Wiki

- [HUD toasts](https://github.com/waigore/empires-of-the-sea/wiki/hud-toasts) —
  the policy, the four sets and the master inventory.
- [Home](https://github.com/waigore/empires-of-the-sea/wiki/Home) links it.
- [The Gazette](https://github.com/waigore/empires-of-the-sea/wiki/the-gazette)
  § Not the Gazette states the Gazette-first rule.
- [Civilian units](https://github.com/waigore/empires-of-the-sea/wiki/civilian-units)
  § Spy no longer claims the court digest arrives as a toast.

## Notes

The two intel rows (a sighting and a closed watch) are kept on purpose: no sheet
carries them, and a strength figure that appears on the plate with no word would
read as a hidden outcome. The master inventory on **HUD toasts** carries every
toast the game can raise, so the next change has one place to update.
