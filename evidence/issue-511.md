# Evidence — issue #511

- Issue: https://github.com/waigore/empires-of-the-sea/issues/511
- Decision: [DR-20261114-01](dr-20261114-01)
- Platform(s) exercised: macOS arm64, headless Godot 4.7.2. AI-only.

## Expected

No declarer repeats a war against the same Tribe or Minor Nation more than ~8
times in a 200-turn campaign, **or** the colonial war is prosecuted; the turn
trace explains a colonial re-declaration the same way a crown one is explained
(`memory: -N`).

## Proof

Harness: `tools/ai_vs_ai.gd --ai=full --turns=200 --seed=1500 --size=1`;
declarations counted from the per-turn `events` stream (`"<A> declares war on
<B>."`).

| Reading | Before (`origin/main` 6236855) | After |
|---|---:|---:|
| Declarations, whole campaign | 119 | 66 |
| France → Maya | 40 | 8 |
| France → Scotland | 40 | 9 |
| England → United Provinces | 3 | 3 |
| France → United Provinces | 3 | 3 |
| Spain → United Provinces | 3 | 3 |

The two carousel pairs carried 79 of 119 declarations (66%) before and 17 of 66
after; every crown pair is unchanged, so the change is confined to the target
class DR-20261113-25 excluded.

Mechanism (shipped):

- `AiWarMemory` reads every pair (`_reads_grudge` removed); `weariness` and
  `truce` keep their arithmetic and registry knobs.
- `AiWarMemory.outmatches` makes the "clearly stronger" exemption **peer-only**,
  so strength against a Tribe no longer switches weariness off.
- `AiDiplomacyPlanner.decide` stamps `memory: -N` on the candidate row, and a
  barred Tribe re-declaration blocks with `war desire too low` — the same trace
  a crown pair prints.
- No new state: `AiTurn` already recorded `note_war`/`note_truce` for every pair.

Tests: `test_ai_war_memory` — the colonial truce and its expiry, the colonial
weariness, the truce that bars a Tribe re-declaration, the court that outmatches
a Tribe and still tires, and the empty guards on each reading.

### Re-measured after the merge

Independent run on the merged tree (`origin/main` `69f456e`, PR #522), same
harness and seed: **66 declarations**, France → Maya **8**, France → Scotland
**9**, France → Denmark 6, and every crown pair unchanged (England → United
Provinces 3, France → United Provinces 3, Spain → United Provinces 3). The
carousel pairs now re-declare only when the 30-turn truce expires, not at the
4-turn cooldown.

## Still open

`#476`: courts land in the New World but still complete no Tribe chain (first
contact → overtures → Join Empire), so no New World **province** is owned at turn
200. That is the colony chain, not the declaration memory.
