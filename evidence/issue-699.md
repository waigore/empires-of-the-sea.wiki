# Evidence — issue #699

- Issue: https://github.com/waigore/empires-of-the-sea/issues/699
- PRs (all merged):
  - https://github.com/waigore/empires-of-the-sea/pull/711 (engine: bridge, projector, docs, tests, playtest)
  - https://github.com/waigore/empires-of-the-sea/pull/712 (companion skill + facades)
  - https://github.com/waigore/empires-of-the-sea/pull/731 (Android arg path + `adb forward` correction)
  - https://github.com/waigore/empires-of-the-sea/pull/732 (skill wording: forward)
  - https://github.com/waigore/empires-of-the-sea/pull/738 (`user://agent_debug.enable` opt-in for Android)
  - https://github.com/waigore/empires-of-the-sea/pull/740 (skill wording: enable file)
  - https://github.com/waigore/empires-of-the-sea/pull/744 (INTERNET permission for the debug APK)
  - https://github.com/waigore/empires-of-the-sea/pull/759 (docs/index + skill facades aligned to `adb forward`)
  - Android debug APK sync PRs into `android-debug` (#714/#715/#734/#741/#746); latest release:
    https://github.com/waigore/empires-of-the-sea/releases/tag/android-debug/2026-11-15/fa3b7b363be93b6342e86307c193fce4b93dc0e8
- Platform(s) exercised: macOS desktop (headless drive + unit suite) and an
  Android 16 emulator (Medium_Phone_API_36.1) with the published debug APK,
  `run-as` enable file, `adb forward`, and a live host-side WebSocket probe.

## Expected

Opt-in localhost WebSocket (off by default, never on release exports);
query-only god-mode `dump` (`SaveCodec.capture` + live overlays) and
`observer` / `get` / `session` / `ping` ops; desktop + Android debug paths;
`docs/agent-debug.md` + README/android-debug links, wiki tooling page,
companion skill + facades; unit tests for the projector JSON shape.

## Proof

### Android emulator — live protocol over `adb forward` (the decisive run)

The published debug APK (`android-debug/2026-11-15/fa3b7b36`, main's tree)
with the enable file, driven through the real game flow (title → setup →
capital chart → map), then probed from the host:

```text
godot: AgentDebugBridge: listening on 127.0.0.1:8765      (logcat)

ping: {'data': {'pong': True}, 'id': 1, 'ok': True}
session: {'turn': 1, 'year': 1500, 'player_faction': 0, 'seed': 205152,
          'map_size': [96, 64], 'region': 0}
get live.ai_mode: {'data': 'full', 'id': 3, 'ok': True}
dump: 18 top keys; live overlays: ['ai_live_faction', 'ai_mode', 'ai_trace',
      'ai_turns', 'announced_decisions', 'court_reports', 'hover', 'hud',
      'market_report', 'observer_mode', 'region', 'selection',
      'turn_suspended']
observer rows: 6 leader: 1
garbage: {'error': 'frames must be JSON objects', 'id': -1, 'ok': False}
unknown path: {'error': "no data at 'mystery'", 'id': 6, 'ok': False}
```

### Desktop — the same protocol over a real flag launch

`playtests/playtest_agent_debug.gd` launches the real flow with
`-- --agent-debug=8901` and asserts the whole protocol:

```text
e2e_agent_debug: bridge listening on 127.0.0.1:8901 (session turn 1)
e2e_agent_debug: session: turn 1, 1500, 0
e2e_agent_debug: get live.ai_mode -> full
e2e_agent_debug: get mystery -> no data at 'mystery'
e2e_agent_debug: dump: 18 top keys, live overlays 13 keys, ai_turns 0
e2e_agent_debug: garbage -> frames must be JSON objects
e2e_agent_debug: PLAYTEST PASS — agent debug bridge
```

The same drive fails loudly if the bridge boots without the flag — the
default-off contract is asserted, not assumed.

### Unit suite

```text
gd-tools test … impacted suites: 534 passed, 0 failed
tests/test_agent_debug_bridge.gd: 18 cases (projector JSON shapes, flag
parser, enable file, in-process loopback round trip)
Patch coverage gate: PASS (94% vs 80% required, #738; 100% on #731)
e2e_smoke: all asserts passed · lint_arch OK · docs 41/41 ≤ 500 words
```

## Findings the device run surfaced (all fixed and merged)

1. **`adb reverse` was the wrong tunnel** (#699's proposal): a device-side
   listener is reached with `adb forward` (host→device). Docs + skill
   corrected (#731/#732).
2. **The launcher alias drops the launch intent's `command_line` extra** —
   confirmed against the Godot 4.7 template's own instrumented tests, which
   assert the drop. Android's opt-in is the one-line `user://agent_debug.enable`
   (consumed on the boot that reads it) (#738/#740).
3. **Android denies `socket()` without the INTERNET permission** — the debug
   preset now carries it; the release player export does not, and the bridge
   refuses to start on release exports anyway (#744).
4. A full-world `dump` is one ~123 KB text frame; the 64 KB peer defaults
   failed the first send (`ERR_OUT_OF_MEMORY`) — each accepted peer gets a
   1 MB WebSocket buffer both ways (#711 follow-up).

## Notes

- The projector (`AgentDebugDump`) is node-free and query-only; the bridge
  Node owns only the socket, and MapScreen hosts it inert without the flag
  (`test_the_screen_hosts_an_inert_bridge`).
- Release exports are double-locked: `template_release` refusal in
  `AgentDebugBridge._ready`, and the release preset carries no INTERNET
  permission for the app at all.
