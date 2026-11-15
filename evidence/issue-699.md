# Evidence — issue #699

- Issue: https://github.com/waigore/empires-of-the-sea/issues/699
- PRs:
  - https://github.com/waigore/empires-of-the-sea/pull/711 (engine: bridge, projector, docs, tests, playtest)
  - https://github.com/waigore/empires-of-the-sea/pull/712 (companion skill + facades; merged)
- Platform(s) exercised: macOS desktop (headless drive + unit suite). Android
  debug APK planned via a PR into `android-debug`; device `adb reverse` run
  needs a physical device (no `adb` on this host).

## Expected

Opt-in localhost WebSocket (off by default, never on release exports);
query-only god-mode `dump` (`SaveCodec.capture` + live overlays) and
`observer` / `get` / `session` / `ping` ops; desktop + Android debug paths;
`docs/agent-debug.md` + README/android-debug links, wiki tooling page,
companion skill + facades; unit tests for the projector JSON shape.

## Proof

### The protocol over a live socket (real flag, real loopback)

`playtests/playtest_agent_debug.gd` launches the actual game flow
(title → setup → capital chart → map) with `-- --agent-debug=8901`, then walks
the protocol over a loopback WebSocket:

```text
e2e_agent_debug: bridge listening on 127.0.0.1:8901 (session turn 1)
e2e_agent_debug: session: turn 1, 1500, 0
e2e_agent_debug: get live.ai_mode -> full
e2e_agent_debug: get mystery -> no data at 'mystery'
e2e_agent_debug: dump: 18 top keys, live overlays 13 keys, ai_turns 0
e2e_agent_debug: garbage -> frames must be JSON objects
e2e_agent_debug: bridge stopped cleanly
e2e_agent_debug: PLAYTEST PASS — agent debug bridge
```

The same drive fails loudly if the bridge boots without the flag — the
default-off contract is asserted, not assumed. One full-world `dump` stringifies
to ~123 KB, so each accepted peer gets a 1 MB WebSocket buffer both ways (a
first send over the 64 KB default failed with `ERR_OUT_OF_MEMORY`; found by
this drive, fixed in the bridge).

### Unit suite (projector JSON shapes, flag parser, in-process loopback)

```text
gd-tools test … 8 impacted suites
Total 526 · Passed 526 · Failed 0        (tests/test_agent_debug_bridge.gd: 12/12)
Patch coverage gate: PASS (85% vs 80% required)
e2e_smoke: all asserts passed
lint_arch OK (RUB-P3-01…05) · docs 41/41 ≤ 500 words · impact map complete (635 paths)
```

### Docs / wiki / skill

- `docs/agent-debug.md` (≤500 words), indexed in `docs/README.md`;
  `adb reverse` note in `docs/android-debug.md`.
- Wiki tooling page: [Agent-debug-bridge](Agent-debug-bridge), linked from Home.
- Companion skill `.agents/skills/agent-debug-bridge/` + Cursor / OpenCode /
  Grok facades + catalog row (#712) — skills-only PR, `skills-isolation` green.

## Notes

- The projector (`AgentDebugDump`) is node-free and query-only; the bridge
  Node owns only the socket, and MapScreen hosts it inert without the flag
  (`test_the_screen_hosts_an_inert_bridge`).
- Release exports are refused via `template_release` in
  `AgentDebugBridge._ready`.
- Remaining for full acceptance: the Android half — debug APK (PR into
  `android-debug`) and one `adb reverse` device run when a device is available.
