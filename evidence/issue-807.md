# Evidence — issue #807

- Issue: https://github.com/waigore/empires-of-the-sea/issues/807
- PRs: none yet — the bundle is unimplemented
- Platform(s) exercised: headless desktop (the family's harness)

## Status

Open — the owner's pick, no runs on a bundle tree yet. This page collects the
bundle's own acceptance runs when they happen. The inherited measurement base
is the superseded family's pages:

- [evidence/issue-766](issue-766) — the ten measured levers and their
  rejections; the famine arithmetic (the book's 24–26 units a turn against 124
  wanted; the ward surge; the hold-count pin)
- [evidence/issue-474](issue-474) — the muster deadlock: the material row, the
  seat recall, the slot/labour/chest claims, the hand reservation's measured
  cost
- [evidence/issue-603](issue-603) — the escalation family
  (#616/#655/#666/#765/#800), the muster chest as the binding floor, and the
  seventh pass's #798 freeze (#808)
- [evidence/issue-676](issue-676) and [evidence/issue-489](issue-489) — the
  destitute signature's opening readings

## Expected (the bundle's gate)

Seed 1500 / Standard / 200 turns, `--ai=full`: no whole-workforce strike after
t20; `reinforce` rows in turns 41–160 non-zero for at least three courts; a
winner inside 200 turns; ai-bench at or above the committed baseline (1875.06,
funded 88.32); muster legality identical on the human path.

Two measurement caveats the issue carries: the combined lever has never been
measured (the last estate-×2 run, `e1cb007`, predates merged
#800/#803–#805), and the board is currently frozen — #798's 0 province
changes after t50 ([#808](issue-808)) — so the acceptance run should land with
or after the freeze's fix.

## Reproduce

```text
godot --headless --path . --script res://tools/ai_vs_ai.gd -- \
    --turns=200 --seed=1500 --size=1 --runs=1 --ai=full --out=<dir>
```
