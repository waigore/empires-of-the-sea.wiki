# Evidence — issue #1393

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1393
- PRs: [#1395](https://github.com/waigore/empires-of-the-sea/pull/1395) (code,
  merged `97af0fa2`), [#1396](https://github.com/waigore/empires-of-the-sea/pull/1396)
  (skill, merged `692aeebc`)
- Platform(s) exercised: Linux desktop — Godot 4.7.2, Xvfb + Mesa llvmpipe
  (OpenGL), ffmpeg 9.0.1

## Expected

- Toggle the mode on/off; capture hotkeys only work while it is on.
- Overlay menu and hotkeys both take a screenshot and start/stop video.
- Each finished capture takes a typed comment.
- Seed, turn/year, crown, build/commit and platform auto-attach to every
  artifact and the report.
- Artifacts land in a temp game-cache folder and composite into a report.
- A person or agent can file GitHub issues from the report.
- The companion skill ships; the debug bridge stays separate.
- Desktop-only for this issue.

## Proof

### The mode is off by default

The chart mounts with a compact **Capture** plaque at the top right. **F9**
turns the mode on. While it is off, **F10** and **F11** do nothing
(`test_shot_and_record_hotkeys_wait_for_the_mode`). On mobile the node is freed
and the pause keys page hides the capture group
(`PlaytestCapture.supported()`, `KeyReference.groups()`).

### Capture bar

![Capture bar over the chart](images/issue-1393-capture-bar.png)

The plaque reads **Capture: on / Shot / Record / Ready**. It sits under the top
bar and clear of the resource chips and End Turn. **F9** opened it; the shot
was taken with **F10** through the same controller the button calls.

### Comment sheet

![Comment sheet over the chart](images/issue-1393-comment-sheet.png)

Every finished capture opens the typed comment sheet. **Save comment** attaches
the text; **Skip** keeps the entry with an empty comment. The sheet takes the
keyboard, so **F10**/**F11** wait until it closes.

### Report

[`issue-1393-report.md`](issue-1393-report.md) — four screenshots, two typed
comments and the session bag in the header: seed **1500**, turn **1** (year
**1500**), crown **Spain**, region **Old World**, build **0.1.0** (commit
**dev**), platform **Linux 24.04**, UTC timestamp.

The same data is in `report.json` next to it: `{"meta": {...}, "entries": [...]}`.
`PlaytestReport.issue_draft(entry, meta, label)` turns one entry into a
`todo` + `bug`/`enhancement` issue draft.

### Video

[`issue-1393-video.mp4`](issue-1393-video.mp4) — H.264, 1280x720, 3 frames at
10 fps. The probe started recording, stopped after three frames, and the
background ffmpeg finished with status **Video saved**;
[`issue-1393-video-report.md`](issue-1393-video-report.md) shows the entry
naming `video-0001/video.mp4`. Without ffmpeg the JPEG frames stay as the
artifact and the report says so.

### Tests

```text
$ gd-tools test tests/test_playtest_capture.gd
25 passed, 0 failed

CI `tests` (tier-1 impacted suites + 80% patch coverage): passed in 3m42s.
CI `build`, `e2e-smoke`, `arch-lint`, `docs-lint`, `skills-isolation` and
`ai-bench-report`: passed.

$ python tools/lint_arch.py --require-rules-tests
arch-lint OK (RUB-P3-01…05).

$ python tools/lint_docs_words.py
docs/README.md 500 ok, docs/agent-debug.md 495 ok, docs/playtest-capture.md 399 ok
```

## Notes

- `PlaytestPlatform` keeps every OS/display call under `scripts/platform/`
  (RUB-P3-05); the capture code never names an OS.
- The agent debug bridge is unchanged. `docs/agent-debug.md` points at the
  capture page and keeps the two tools separate.
- The companion skill is `.agents/skills/playtest-capture/` with Cursor,
  OpenCode and Grok facades. Free-playtest, hunt-defects and victory-playtest
  now use it on desktop runs.
- Capture IO (viewport grab, ffmpeg) is exercised here by hand; the unit suite
  proves the metadata, report, overlay and controller state machine.
