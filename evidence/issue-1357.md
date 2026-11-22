# Evidence — issue #1357

- Issue: https://github.com/waigore/empires-of-the-sea/issues/1357
- PR: https://github.com/waigore/empires-of-the-sea/pull/1377
- Merged: `4797cf9e` (squash of PR #1377)
- Platform(s) exercised: the seed-1500 full-AI batch
  (`tools/ai_vs_ai.gd --ai=full --runs=2`, 200 turns, `--historical`), and
  throwaway headless probes on the same seeds that mirror the batch's own
  boot (observer mode, observer panel stopped, `view_live` off) and print
  every fleet's berth, mission and hulls each turn.

## Expected

From the issue: in a 200-turn Standard all-AI run at seed 1500, `navy.sortie`
is exercised at least once — or reads `gated` naming the gate that held every
court — and the batch reaches its cap with no coverage failure.

## The sortie's precondition

`AiNavalFight.best_target` names a fight only when the court is at war and a
hostile squadron stands in water the squadron can enter; `kind_for` calls a
port warship's fight `sortie`. So the row needs **a port squadron holding a
warship, at war, with a hostile squadron in a sortie zone**. The two runs
never hold all three:

**Run 0 (seed 1500) — the hulls are gone.** Per court: 2–4 hulls at t5, then
zero. Spain, England, the United Provinces and Sweden lose their whole home
fleet in the t6–t7 battles; France and Portugal hold one hull each to t50 and
then none. Sweden relays a single sloop around t100 and keeps it. The sinking
is heavier than the trace says: `ShipTurnPass.resolve_battles` fights every
region "visible or not", but only the on-screen region reports its battles,
and every commerce raid draws a merchant hull straight out of the victim's
home fleet (`NavalHullLoss.draw` → `home.remove_hull`). No `breaks up` event
appears all age, so the yard's breaker is not the remover.

**Run 1 (seed 1501) — the hostile squadron is missing.** Spain keeps a
4-hull port squadron with a sloop in it at her seat from t10 to t201 — the
exact sortie posture — and England and Portugal each relay one sloop around
t100. But Spain's wars are all with minor courts (Scotland, Austria, Genoa,
Poland, Venice, Denmark, Inca: 85 war and peace events, no Great Power among
them), and a minor holds no squadron. The Great Powers that do hold a sloop
are never at war with the crown whose port can reach them.

**Both runs — nothing is ever ordered to sea after t3.** `navy.pursue` reads
7 orders, all at t2..t3, in 400 crown-turns: after the opening no fleet moves
at all.

## Why no hull is replaced

The yard is not short of money: the navy claim reads `reserve.navy fabric
1/1, lumber 1/1 funded` while the chest stands at 5500. It is short of
materials, and the court cannot make or buy them:

- The worker pools sit at 0–2 from the opening (Spain's t40 row: peasants 0,
  workers 0, harvest 1). Every build-input recipe costs labour 2
  (`production_recipes`: lumber, `fabric_from_wool`, paper), so fabric and
  lumber read 0.
- The refill is a closed loop: a peasant recruit costs `fabric × 2`
  (`WorkerPool.RECRUIT_MATERIAL`) and the trained tiers need paper — both
  need the labour the court does not have.
- The market cannot help: with no surplus to offer, the staged rows are
  timber, horses, meat and grain all age — no fabric or lumber is ever sold
  by anyone, because no court can weave or saw.
- The result: **124 "Insufficient materials" yard refusals** across the two
  runs, 7 fleet sloops laid (t8..t168, 4 of 6 crowns), 0 broken up.

## The reachable-state attempt (measured, not kept)

The first reading of the issue asked for a reachable state, not a
reclassification. The yard's own material row was made buyable behind the
chest it banks (`trade_plan`'s works floor against `market.min_treasury`) —
the chest can never close for want of the cloth the launch spends. Measured
on the tree of that day: refusals 186 → 124 and lays 3 → 7, but still zero
sorties, and the naval trace got *worse* (`pursue` collapsed to t2..t3,
`home` to 0). The lever was real but the blocker is the hull wipe-out and the
frozen pool above — a fleet-lifecycle and economy defect, not a naval-policy
one — so the change was reverted.

## Resolution (the acceptance's second branch)

Both naval rows are now **policy-gated** (`major: false`) with the gate they
never meet named:

> `navy.sortie` — a port squadron holding a warship, at war, with a hostile
> squadron in water it can reach
>
> `navy.home` — a squadron afloat with a harbour to reach (at peace, or a court
> at war keeping no holds in port at its seat)

`navy.home` is gated with the sortie because it fails for the same measured
reason: with nothing ordered to sea after t3 there is no squadron to bring
home either — Spain's port squadron is already home, and the relayed sloops
are never ordered out. The underlying wipe-out and frozen-pool defect is
filed as #1375.

## Proof

### The batch gate (acceptance)

`tools/run.sh --headless --script res://tools/ai_vs_ai.gd --
--turns=200 --seed=1500 --size=1 --runs=2 --ai=full --historical` on this
branch, exit 0, 200-turn cap:

```
Exercised 18 of 22 · never-exercised major 0
gated  navy.sortie  sortie  0  0/6  —  a port squadron holding a warship, at war,
                                        with a hostile squadron in water it can reach
gated  navy.home    home    0  0/6  —  a squadron afloat with a harbour to reach
                                        (at peace, or a court at war keeping no holds
                                        in port at its seat)
ok     navy.pursue  pursue  7  5/6  t2..t3
ok     navy.launch  build   7  4/6  t8..t168   aim ranked 1739, funded 132
```

The rows above the navy show the rest of the checklist still proving itself:
`army.muster` 46 (6/6), `land.march` 35 (4/6), `land.assault` 13 (4/6),
`colonise.voyage` 101 (6/6), `economy.production` 620 (6/6).

### The unit test

`tests/test_ai_rules.gd::test_the_naval_rows_name_the_gate_that_holds_them`
pins both gated verdicts, their zero counts, the named gates, and that neither
row lands in `missing_major`.
