# Agent Debug Bridge

Tooling contract for agents (not Game rules). Opt-in localhost WebSocket that
attaches to a running campaign and answers query-only god-mode queries — no
screenshots, no save files, no writes. Docs mirror: `docs/agent-debug.md` in
the game repo. Companion skill: `.agents/skills/agent-debug-bridge`.

## Enable

```bash
godot --path . -- --agent-debug=8765     # user args come after `--`
```

- Off by default; refused on release player exports.
- Binds `127.0.0.1` only (TCP loopback). Never `0.0.0.0`; no Unix sockets in v1.
- Bare `--agent-debug` = port 8765; malformed / out-of-range port = off.
- Android debug builds: same in-app listener; on the host run
  `adb reverse tcp:8765 tcp:8765` first, then connect to
  `ws://127.0.0.1:8765`.

## Protocol

Text JSON frames; exactly one answer per request:

```json
{"id":1,"op":"ping"}
{"id":2,"op":"session"}
{"id":3,"op":"dump"}
{"id":4,"op":"observer"}
{"id":5,"op":"get","path":"economy"}
```

Answers: `{"id":N,"ok":true,"data":...}` or `{"id":N,"ok":false,"error":"..."}`.
Unknown op, unknown path, empty `path` on `get`, and frames that are not JSON
objects all answer an error — a first probe never dangles. A missing `id`
answers with `-1`. A full `dump` is one large text frame (~100 KB and up for a
whole world); the bridge gives each peer a 1 MB WebSocket buffer both ways.

| Op | Returns |
|----|---------|
| `ping` | `{"pong": true}` — connection check |
| `session` | Card: turn, year, player/human faction, seed, map size, region, difficulty, advanced start, campaign state |
| `dump` | Full god-mode bag (below) |
| `observer` | `MapPlayObserver.snapshot(play)`: ranked Great Power scoreboard |
| `get` | One slice of the dump: top-level key or dotted path (`"live.ai_mode"`, `"session.turn"`) |

## The dump shape

`SaveCodec.capture(play)` — the same rules bag a save carries: `version`,
`game_version`, `saved_at`, `session`, `regions`, `visibility`, `economy`,
`market`, `diplomacy`, `ai`, `victory`, `defeat`, `gazette`, `civilians`,
`fleets`, `armies`, `generals`.

Plus the live-only overlays saves omit, under `live`: `observer_mode`,
`ai_mode`, `ai_live_faction`, `ai_turns`, `ai_trace`, `turn_suspended`,
`announced_decisions`, `market_report`, `court_reports`, `selection`, `hover`,
`region`, and cheap `hud` hints (`resource_lens`, `diplomacy_lens`,
`crown_lens`, `defence_lens`, `quick_battle_shown`, `improvements_open`).

Note: a few bag values are Godot `Vector2i`s and stringify as `"(x, y)"`
strings (the save-codec precedent) — parse them as coordinate pairs.

## Android enablement

The launcher alias drops the launch intent's `command_line` extra (a Godot 4.7
template limitation its own instrumented tests assert), so Android's opt-in is
a one-line enable file instead of the command line:

```bash
adb shell run-as com.waigore.empiresofthesea.debug sh -c 'echo 8765 > files/agent_debug.enable'
# force-stop + relaunch the app; the boot reads and consumes the file
```

Then `adb forward tcp:8765 tcp:8765` (`forward`, not `reverse`: the listener
lives on the device) and connect to `ws://127.0.0.1:8765` from the host.
The debug APK carries the INTERNET permission because Android denies `socket()`
without it; the release player export does not, and the bridge refuses to
start on release exports anyway.

## Architecture

- `scripts/debug/agent_debug_bridge.gd` — thin Node hosted by MapScreen; owns
  the socket, flag parse, frame IO. Inert without the flag.
- `scripts/debug/agent_debug_dump.gd` — pure `RefCounted` projector; reads
  `PlaySession`, never writes rules state, never reaches views (REQ-P3-03).

## Security

Loopback-only, opt-in, debug-only channel. Anything on the host that can open
the port can read full god-mode state — treat it as a debug aid, not a player
data surface. Omit the flag when unattended.

## Out of scope (v1)

Orders / turn advance, `0.0.0.0` bind, Unix sockets, GDExtension listeners,
release-store builds, multiplayer.
