# Evidence — issue #1154

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1154
- PRs: https://github.com/waigore/empires-of-the-sea/pull/1158 (merged) and
  https://github.com/waigore/empires-of-the-sea/pull/1163 (follow-up, merged)
- Platform(s) exercised: macOS desktop (headless import, suites, e2e); the
  scoring code has no platform branch, so mobile rides the same path.

## Expected

From the issue: nine new instrumental theme beds of three minutes or more in a
classical/Baroque idiom, existing scores kept, and a continuous rotate over the
new beds and the existing looping beds (stingers stay event-only). Mute and music
volume unchanged; victory/defeat stingers still fire.

## Proof

### Shipped beds

Measured on the encoded Ogg files (`assets/audio/music/`).

| Bed | Seconds | Stereo RMS | Peak | Loop seam | Sample step at the boundary vs the 99.9th percentile |
|-----|---------|-----------|------|-----------|------------------------------------------------------|
| `music_court` | 197.6 | −17.52 dB | 0.72 | ok | 0.000 vs 0.047 |
| `music_exploration` | 196.7 | −17.49 dB | 0.71 | ok | 0.000 vs 0.076 |
| `music_battle` | 198.0 | −16.55 dB | 0.83 | ok | 0.001 vs 0.110 |
| `music_extraction` | 197.4 | −17.50 dB | 0.69 | ok | 0.002 vs 0.083 |
| `music_industry` | 196.9 | −17.53 dB | 0.71 | ok | 0.001 vs 0.153 |
| `music_trade` | 197.0 | −17.49 dB | 0.74 | ok | 0.004 vs 0.088 |
| `music_diplomacy` | 195.8 | −17.50 dB | 0.85 | ok | 0.001 vs 0.099 |
| `music_research` | 197.8 | −17.49 dB | 0.70 | ok | 0.032 vs 0.142 |
| `music_conquest` | 198.0 | −16.80 dB | 0.95 | ok | 0.007 vs 0.099 |

Every bed is over three minutes and sits on the mix target (−16.8 for battle and
conquest, −17.5 for the rest). The existing era beds, the broadside and the two
stingers were not re-encoded.

### The rotate

| Rule | Where | Proof |
|------|-------|-------|
| Order is thirteen beds: era beds and the broadside woven between the theme beds; stingers out | `MusicPlaylist.ROTATION` | `test_the_rotate_covers_every_looping_bed_once` |
| A rotate bed plays unlooped and the next starts when it ends | `AudioDirector.play_rotation`, `_on_bed_finished` | `test_the_rotate_plays_a_bed_once_and_steps_to_the_next`, `test_a_finished_rotate_bed_steps_the_rotate` |
| An explicit looping bed (the battle tune) pauses the rotate | `play_music(track, fade, loop)` | `test_an_explicit_bed_pauses_the_rotate` |
| A turn close keeps the tune; a new era re-anchors it | `MapSoundtrack._sync_bed` | `test_a_turn_close_keeps_the_rotate_where_it_is`, `test_a_new_era_re_anchors_the_rotate` |
| The title screen starts the same rotate | `ShellSoundtrack.play_menu_bed` | `test_the_title_bed_rotates_on` |
| Mute, the music knob and the sea swell still hold | `AudioDirector` mix paths | `test_the_rotate_obeys_the_mix` |

### Suites and lints

```text
$ gd-tools test --coverage --timeout 240 --parallel 4 tests/test_audio_rules.gd tests/test_generated_world_rules.gd
│ Total │ Passed │ Failed │ Skipped │ Duration │
│   313 │    313 │      0 │       0 │  2m19.69 │
[OK] All 313 test(s) passed.

$ gd-tools coverage diff --patch --base origin/main --patch-fail-under 80
scripts/audio/audio_director.gd    19 changed  18 covered  (95%)
scripts/audio/map_soundtrack.gd     8 changed   8 covered (100%)
scripts/audio/music_playlist.gd     5 changed   5 covered (100%)
scripts/audio/shell_soundtrack.gd   1 changed   1 covered (100%)
TOTAL                              33 changed  32 covered  (97%)   gate PASS

$ python3 tools/lint_docs_words.py
docs/audio.md            493  ok

$ python3 tools/lint_arch.py
arch-lint OK (RUB-P3-01…05).

$ godot --headless --path . --script res://tools/e2e_smoke.gd
e2e_smoke: all asserts passed

$ godot --headless --path . --script res://tools/e2e_auto.gd
e2e_auto: all asserts passed
```

### Keys of the takes (measured, not promised)

Krumhansl chroma correlation over 65–2100 Hz, on the masters. The reading is
calibrated against the beds that already ship: `music_spanish_main` reads D major
(r 0.948) and `music_age_of_discovery` reads G major (r 0.785), both matching
their briefs; `music_gilded_minuet` reads B minor (r 0.824) where its brief says
G major, which is the drift the generation notes warn about.

| Bed | Brief | Measured | Fit |
|-----|-------|----------|-----|
| `music_court` | C major | A major | 0.775 |
| `music_exploration` | F major | D major | 0.889 |
| `music_battle` | A minor | F major | 0.711 |
| `music_extraction` | D minor | D major | 0.801 |
| `music_industry` | B♭ major | D major | 0.761 |
| `music_trade` | A major | C major | 0.913 |
| `music_diplomacy` | D major | A major | 0.758 |
| `music_research` | E minor | E minor | 0.900 |
| `music_conquest` | G minor | G minor | 0.648 |

Mode (major vs minor) is the least reliable half of this reading — three beds
flip or lose their mode against the brief — and none of the nine sits a semitone
or a tritone from its neighbours, so the rotate crossfades stay in the
diatonic/relative family rather than jumping. Tempo is not reported: the onset
estimator pins at its 50 BPM floor on soft beds and doubles on the busiest, so it
cannot be trusted here. The titles in the manifest come back from the provider
(`A Minor Armada`, `Treaty at D Major`) and repeat the prompt, not the audio;
the in-game catalogue names the beds itself.

## Notes

- Audition: masters are in `tools/audio/masters/music_*.mp3`; shipped beds in
  `assets/audio/music/*.ogg`. A taste pass is the player's call — the metrics
  above prove length, level and seam, not appeal.
- Generation: `python tools/audio/generate_elevenlabs.py` (billed by length,
  two songs at a time on this account), then
  `python tools/audio/finish_elevenlabs.py`.
- Assets grow by 30 MB of shipped Ogg plus 42 MB of masters (192 kbps MP3,
  tracked like the original six). Theme beds encode at Vorbis q4 because they
  are three minutes long; the era beds keep q6.
- `AudioDirector` had to stay inside the 25-method soft cap (`RUB-P3-01`): the
  rotate cost two methods and the dead `mix_state()` passthrough paid for one.
- Follow-up in PR #1163: `play_music`'s new flag is `rotate`, and it only ever
  clears the catalogue's own `loop` answer, so a non-looping entry played through
  it can never loop forever.
