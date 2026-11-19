# Evidence — issue #1044

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1044
- PR: https://github.com/waigore/empires-of-the-sea/pull/1045 (merged)
- Platform(s) exercised: Linux desktop (Godot 4.7.2, Xvfb window 1280×720),
  plus the headless test suites

## Expected

From the issue: a desktop launch with `-- --ai-observer` opens the live full-AI
observer and skips the title screen. The title menu no longer shows
`AI OBSERVER (DEBUG)`. The observer keeps today's defaults (seed 1500,
Standard, six crowns, infinite calendar, save off). Headless
`tools/ai_vs_ai.gd` still works. The switch is desktop only.

## Proof

### The title menu no longer carries the debug door

`godot --path .` opens on the title screen. Only NEW GAME, LOAD GAME and QUIT
are offered.

![title menu without the AI observer button](images/issue-1044-title-menu.png)

### `-- --ai-observer` opens the dashboard, no title menu

`godot --path . -- --ai-observer` boots straight onto the chart with the
`AI OBSERVATORY` plate: turn 6, 1510, seed 1500, six rival crowns, 1x and
"every crown under AI control". The title screen never appears.

![observer dashboard opened from the command line](images/issue-1044-observer.png)

### The session the switch starts

The same launch with `--agent-debug=8899` answers through the debug bridge, so
the defaults are read from the live session, not from the picture:

```text
$ godot --headless --path . -- --ai-observer --agent-debug=8899
{"op":"session"} -> {"observer_mode":true,"human_faction":-1,"ai_mode":"full",
  "infinite_mode":true,"seed":1500,"map_size":[96,64],"turn":1,"year":1500}
{"op":"get","path":"live.observer_mode"} -> true
```

`human_faction: -1` is the empty human slot set the rules call the full-AI
observer; `infinite_mode` lets it outlast the 1800 cap (DR-20261108-05).

### Tests

```text
gd-tools test tests/test_menu_flow.gd tests/test_audio_rules.gd     79 passed
gd-tools test --coverage (same two suites)                          79 passed
gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
  scenes/main.gd 11/12, scripts/ui/main_menu.gd 1/1  -> 92% PASS
python tools/lint_docs_words.py                                     all ≤ 500
python tools/lint_arch.py                                           OK
```

The headless batch harness is unchanged and still runs:

```text
$ godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=3 --seed=1500 --size=0 --runs=1 --ai=noop --out=…
Elapsed: 21.4s for 1 run(s) · 21.4s per run · budget 420s per run
run_00_turns.jsonl · run_00_summary.json written
```

`tests/test_menu_flow.gd` covers the switch parsing (`--ai-observer` alone is
read; `--ai-observer=1` and `--ai-observe` are not), the boot that skips the
title screen, and the removed `observer_pressed` signal.

## Notes

- The switch lives in `scenes/main.gd` (`OBSERVER_FLAG`, `has_observer_flag`,
  `_wants_observer`). It reads user args after `--` and is gated by
  `PlatformDisplay.is_handheld()`, so a handset always opens the title screen.
- `tools/ai_vs_ai.gd` headless batch entry is untouched: same options, same
  JSONL export, same budget gate.
- `docs/ai-observer.md` lists the CLI entry and no longer lists a menu door.
  The wiki Game rules are silent on debug entry points, so no rules page
  changed.